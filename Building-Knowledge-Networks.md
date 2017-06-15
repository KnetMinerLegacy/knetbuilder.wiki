A genome-scale knowledge network (GSKN) is a requirement for KnetMiner. GSKNs can be created using either the Ondex-KnetBuilder graphical user interface (GUI) or command line interface (CLI). This guide will use the CLI version and give an overview of the main steps involved in building a GSKN. 


## Software Requirements
 - Linux server with 16GB RAM or more depending on the size of network
 - JAVA 8
 - Ondex-KnetBuilder [download](https://github.com/Rothamsted/ondex-knet-builder)
 - Ondex-Full

## Data Requirements
 - Zea Mays GFF3 and peptite FASTA [download](http://knetminer.rothamsted.ac.uk/Zea_mays/html/release.html)
 - Arabidopsis knowledge networks [dowload]()

## Folder structure

Since we will create a few smaller "sub"-networks it is useful to create folders for each subnetwork. "Officially" each organism's project is structured like this:

```
knetminer
|
|-- homology (parental folder for all homology related information)
|   |
|   |-- BioMart (homology information from BioMart)
|   |-- Decypher (BLAST or Decypher outputs)
|
|-- ontologies (GO, TO, ec2go etc.)
| 
|-- organisms (organism-specific information)
|   |
|   |-- Maize (this is our newly created folder in which we'll work)
|   |   |-- Gene-Protein (gene-protein network)
|   |   |-- Protein-Domain (protein-domain network)
|   |   |-- pubmed (species-specific publications from MEDLINE/PubMed) 
|   |
|   |-- Arabidopsis ()
|
|-- references (reviewed proteomes from UniProtKB)
|
|-- knets (workflows and GSKNs for KnetMiner)
|   |
|   |-- Maize (Ondex workflow for building MaizeKNET)
|   |-- Arabidopsis (the Arabidopsis GSKN is here)
```

For the rest of this document we'll go through each of these folders.

## Organisms

We will start with the gene and protein network since that is the most basic one we will build the entire network on.

### Gene-Protein

We'll store the gff3 file and the peptides fasta file in `organisms/Maize/Gene-Protein`. Unzip these files if they are zipped. We now need to create a basic workflow that instructs Ondex-KnetBuilder to parse these two files and export into the Ondex Exchange Language (OXL). Here is how the workflow will look like:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Ondex version="3.0">
  <Workflow>
    <Graph name="memorygraph">
      <Arg name="GraphName">default</Arg>
      <Arg name="graphId">default</Arg>
    </Graph>
    <Parser name="fastagff">
      <Arg name="GFF3 File">knetminer-data/organisms/Maize/Gene-Protein/genes.gff3</Arg>
      <Arg name="Fasta File">knetminer-data/organisms/Maize/Gene-Protein/pep.all.fa</Arg>
      <Arg name="Mapping File">knetminer-data/organisms/Maize/Gene-Protein/mart_export.txt</Arg>
      <Arg name="TaxId">4577</Arg>
      <Arg name="Accession">ENSEMBL</Arg>
      <Arg name="DataSource">ENSEMBL</Arg>
      <Arg name="Column of the genes">0</Arg>
      <Arg name="Column of the proteins">1</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Export name="oxl">
      <Arg name="pretty">true</Arg>
      <Arg name="ExportIsolatedConcepts">true</Arg>
      <Arg name="GZip">true</Arg>
      <Arg name="ExportFile">knetminer-data/organisms/Maize/Gene-Protein/Gene-Protein.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
    <Export name="graphinfo">
      <Arg name="ExportFile">knetminer-data/organisms/Maize/Gene-Protein/Gene-Protein-Stats.xml</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
  </Workflow>
</Ondex>
```

Fastagff parser
 - Set GFF3 and Fasta File to what you've just downloaded.
 - Set TaxId to the taxonomy ID of your organism.
 - Set Accession to where the cross-reference database (xref).
 - Set DataSource to where the data comes from (provenance).

Save the workflow to a file (e.g. my_workflow.xml) and run ondex-mini:

  `bash runme.sh knetminer-data/organisms/Maize/Gene-Protein/my_workflow.xml`

This should create the file Gene-Protein.oxl that you can open in the Ondex GUI. Check: Are the gene and protein numbers same as in the gff and fasta file? Are the gene and protein concepts connected via a relation? Are the names and labels correct?

It should look like this:

![Working Ondex connection](http://i.imgur.com/5Mcs3U3.png)

And the XML report should have something like:

```
      <conceptClasses>
        <conceptClass>
          <id>Gene</id>
          <count>101040</count>
        </conceptClass>
        <conceptClass>
          <id>Protein</id>
          <count>101040</count>
        </conceptClass>
      </conceptClasses>
      <relationTypes>
        <relationType>
          <id>enc</id>
          <count>101040</count>
        </relationType>
      </relationTypes>
```

If you can not see relations between genes and proteins then the parser was not able to establish the link automatically and you need to provide the gene-protein mapping as an additional parameter "Mapping File". If everything looks OK, congratulations, you have your beginner's network of genes connected to the proteins they encode.

## Adding protein domains

Now let's add some protein domains. You can get domains from [BioMart](http://plants.ensembl.org/biomart/martview/),  choose "Zea Mays". Click on "Features", de-select everything under "Gene Attributes" and select only "Protein stable ID". Open "Protein Domains" and select "InterPro ID", "InterPro short description" and "InterPro description". You'll see a few example rows. Click on "Results" in the top left corner and you'll see the beginning of the table, download the whole table using the "Go" button into `organisms/Brassicaoleracea/Protein_Domain/Protein_InterPro/Protein_InterPro.txt`.

You can (optionally) remove lines without InterPro domains using 

    awk '{if ($2 != "")  print}' Protein_Interpro.txt > Fixed_Protein_Interpro.txt
    mv Fixed_Protein_Interpro.txt Protein_Interpro.txt

The TAB file looks like this

| Protein stable ID | Pfam ID | Interpro ID | Interpro Short Description | Interpro Description |
|--- | --- | --- | --- | --- |
|GRMZM5G836994_P01 |PF01348| IPR002866| Maturase_MatK |Maturase MatK |
|GRMZM5G836994_P01 |PF01348| IPR024937| Domain_X | Domain X |
|Zm00001d024998_P093 |PF02785|IPR000022|Carboxyl_trans| Carboxyl transferase|


We are going to create a network from the above table using following workflow: 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Ondex version="3.0">
  <Workflow>
    <Graph name="memorygraph">
      <Arg name="GraphName">default</Arg>
      <Arg name="graphId">default</Arg>
    </Graph>
    <Parser name="tabParser2">
      <Arg name="InputFile">knetminer-data/organisms/Maize/Protein-Domain/mart_export.txt</Arg>
      <Arg name="configFile">knetminer-data/organisms/Maize/Protein-Domain/config.xml</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Export name="oxl">
      <Arg name="pretty">true</Arg>
      <Arg name="ExportIsolatedConcepts">true</Arg>
      <Arg name="GZip">true</Arg>
      <Arg name="ExportFile">knetminer-data/organisms/Maize/Protein-Domain/Protein-Domain.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
  </Workflow>
</Ondex>
```


The `tabParser2` is a generic tabular parser that can be easily configured with `configFile`:

```xml
<?xml version = "1.0" encoding = "UTF-8" ?>
<parser 
	xmlns = "http://www.ondex.org/xml/schema/tab_parser"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

	<delimiter>\t</delimiter>
	<quote>"</quote>
	<encoding>UTF-8</encoding>
	<start-line>1</start-line>
	
	<concept id = "prot">
		<class>Protein</class>
		<data-source>ENSEMBL</data-source>
		<accession data-source="ENSEMBL">
		       <column index='0' />
		</accession>
	</concept>

	<concept id = "protDomain">
		<class>ProtDomain</class>
		<data-source>ENSEMBL</data-source>
		<name preferred="true">
		        <column index='3' />
		</name>
		<name>
			<column index='1' />
		</name>
		<accession data-source="IPRO">
			<column index='2' />
		</accession>
		<attribute name="Description" type="TEXT"> 
			<column index='4' />
		</attribute>
	</concept>

	<relation source-ref="prot" target-ref="protDomain">
		<type>has_domain</type>
	</relation>

</parser>
```

For more information on the Tabular Parser go [here](). 

## Connecting the sub-networks into one big network

At this stage, we have at least two networks - one linking genes to proteins and one linking proteins to domains. For ease of working we'll merge these three networks into one by running:

`bash runme.sh my_workflow_2.xml`

where my_workflow_2.xml looks like this:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Ondex version="3.0">
  <Workflow>
    <Graph name="memorygraph">
      <Arg name="GraphName">default</Arg>
      <Arg name="graphId">default</Arg>
    </Graph>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/organisms/Brassicaoleracea/Gene_Protein/Gene_Protein.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/organisms/Brassicaoleracea/Protein_Domain/Protein_PFam/Protein_Pfam_fixed.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Mapping name="lowmemoryaccessionbased">
      <Arg name="IgnoreAmbiguity">false</Arg>
      <Arg name="RelationType">collapse_me</Arg>
      <Arg name="WithinDataSourceMapping">true</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="ConceptClassRestriction">Gene</Arg>
      <Arg name="ConceptClassRestriction">Protein</Arg>
      <Arg name="DataSourceRestriction">ENSEMBL_PLANTS</Arg>
    </Mapping>
    <Transformer name="relationcollapser">
      <Arg name="CloneAttributes">true</Arg>
      <Arg name="CopyTagReferences">true</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="RelationType">collapse_me</Arg>
    </Transformer>
    <Export name="oxl">
      <Arg name="pretty">true</Arg>
      <Arg name="ExportIsolatedConcepts">true</Arg>
      <Arg name="GZip">true</Arg>
      <Arg name="ExportFile">qtlnetminer/organisms/Brassicaoleracea/Brassicaoleracea.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
    <Export name="graphinfo">
      <Arg name="ExportFile">qtlnetminer/organisms/Brassicaoleracea/Brassicaoleracea_Report.xml</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
  </Workflow>
</Ondex>
```
This will compare the accessions of all concepts/nodes in the network and merge them if they are identical. The output is a single network linking genes, proteins and domains.

The Brassicaoleracea_Report.xml is XML without any linebreaks, here's a piece of Python to pretty-print the XML:

    python -c 'import lxml.etree as etree; x = etree.parse("Boleracea_report.xml"); print etree.tostring(x, pretty_print = True)'

(depends on lxml)

## Homology

Next, we'll see whether we can connect some homologous proteins to our _B. oleracea_ proteins.

### BioMart

Here we'll get the required data from BioMart and transform it into a Ondex network connecting _B. oleracea_'s proteins to their homologues. First, go on [BioMart](http://plants.ensembl.org/biomart/martview/b0290503aa21e7aa6465382793942ba3) and choose "Brassica oleracea". 

Click on "attributes", click on "Homologs", for now we'll get the homologs for _A. thaliana_. Under "Gene", de-select everything under "Gene Attributes" and select only "Protein stable ID". Then open "Orthologs" and select "Arabidopsis thaliana protein stable ID", "Homology type", "% identity", "Arabidopsis thaliana % identity" and "Orthology confidence [0 low, 1 high]". 

Then, scroll back up and click "Results" on the top left corner. You'll see a few example results, click on "Export all results to"'s "Go" button to get all results as a tab-delimited file. The header of that file should look something like this:

```
Protein stable ID	Arabidopsis thaliana protein stable ID	Homology type	% identity	Arabidopsis thaliana % identity	Orthology confidence [0 low, 1 high]
Bo7g103870.1	AT4G15630.1	ortholog_many2many	86	86	1
Bo7g103870.1	AT4G15620.1	ortholog_many2many	84	84	1
Bo7g104070.1	AT4G15880.1	ortholog_one2many	75	71	1
Bo7g104270.1					
Bo7g104470.1	AT4G16490.1	ortholog_one2many	87	84	1
(etc.)
```

Now there are a few lines where the _B. oleracea_ proteins did not show a homology to _A. thaliana_ like 'Bo7g104270.1' here, delete these using any tool or programming language you like, here in AWK:

    awk '{if ( $2 != "") print}' your_file > your_cleaned_file.txt

Save that table under `homology/BioMart/Boleracea_Arabidopsis.txt`. 

Here's the TAB configuration to create a graph out of it:

`TODO`

Use Ondex' Keyword filter field on the top right to search for any single gene and see if the graph was created correctly (are the nodes named correctly? Is there a connection between the _Arabidopsis_ nodes and the _Maize_ nodes?). If everything looks OK, export the graph using "File -> Save graph as.." to `homology/BioMart/Maize_Arabidopsis.oxl`. 


### Decypher

This folder contains Decypher BLAST outputs. You can also use "standard" BLAST  as long as you slightly change the Ondex tabular config. For this example, we'll describe a Decypher run against all reviewed plant proteins in [UniProtKB](http://www.uniprot.org/uniprot/?query=taxonomy%3A33090+NOT+taxonomy%3A3702+AND+reviewed%3Ayes). After running Decypher, we received a table like this:

```
QUERYLOCUS	TARGETLOCUS	SCORE	SIGNIFICANCE	PERCENTALIGNMENT	PERCENTQUERY	PERCENTTARGET	QUERYSTART	QUERYEND	TARGETSTART	TARGETEND	QUERYLENGTH	TARGETLENGTH
AT3G05780.1	P93648	2795.00	0.000000	64	62	60	92	923	69	958	924	964
AT3G05780.1	Q0J032	1106.00	2.2e-144	41	26	27	354	920	314	872	924	884
AT3G05780.1	O04979	1089.00	4.9e-142	41	25	26	354	913	315	869	924	887
AT3G05780.1	P93647	1089.00	4.9e-142	41	25	26	354	920	315	873	924	885
AT2G27490.4	Q94DR2	791.00	1.3e-101	63	62	63	1	227	1	227	232	230
(etc.)
```

We will use all of this information to connect the concepts in the knowledge graph, this is the Ondex Tabular Parser configuration to create a protein-protein network for the above table:

```xml
<?xml version = "1.0" encoding = "UTF-8" ?>
<parser 
	xmlns = "http://www.ondex.org/xml/schema/tab_parser"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

	<delimiter>\t</delimiter>
	<quote>"</quote>
	<encoding>UTF-8</encoding>
	<start-line>1</start-line>
	
	<concept id="protL">
		<class>Protein</class>
		<data-source>Decypher</data-source>
		<accession data-source="UNIPROTKB">
			<column index='1' />
		</accession>
	</concept>
	
	<concept id="protR">
		<class>Protein</class>
		<data-source>Decypher</data-source>
		<accession data-source="TAIR">
			<column index='0' />
		</accession>
	</concept>
	
	<relation source-ref="protR" target-ref="protL">
		<type>h_s_s</type>
		<evidence>Decypher-SW</evidence>
		<attribute name="ALGORITHM" type="TEXT">Smith-Waterman</attribute>
		<attribute name="SCORE" type="NUMBER">
			<column index='2' />
		</attribute>
		<attribute name="E-VALUE" type="NUMBER">
			<column index='3' />
		</attribute>
		<attribute name="PERCENTALIGNMENT" type="NUMBER">
			<column index='4' />
		</attribute>
		<attribute name="PERCENTQUERY" type="NUMBER">
			<column index='5' />
		</attribute>
		<attribute name="PERCENTTARGET" type="NUMBER">
			<column index='6' />
		</attribute>
		<attribute name="QUERYSTART" type="NUMBER">
			<column index='7' />
		</attribute>
		<attribute name="QUERYEND" type="NUMBER">
			<column index='8' />
		</attribute>
		<attribute name="TARGETSTART" type="NUMBER">
			<column index='9' />
		</attribute>
		<attribute name="TARGETEND" type="NUMBER">
			<column index='10' />
		</attribute>
		<attribute name="QUERYLENGTH" type="NUMBER">
			<column index='11' />
		</attribute>
		<attribute name="TARGETLENGTH" type="NUMBER">
			<column index='12' />
		</attribute>
	</relation>
</parser>
```

This will insert all of the BLAST details like e-value etc. as attributes to the relation (edges) in the knowledge graph. For posterity, save the code under `homology/Decypher/Boleracea_Bnapus_Decypher_console.txt` and save the resulting knowledge graph in `homology/Decypher/Boleracea_Bnapus_Decypher_BlastP.oxl`.

OPTIONAL: You can of course run BLAST against many more databases and insert the results here - currently, the _Brassica oleracea_ graph also contains Decypher results using the UniProtKB database.

## Putting it all into one massive network

You can now merge all of the above, plus the pre-made networks for _A. thaliana_ and UniProtKB from Rothamsted Research using this XML file. If you're missing any of the Arabidopsis or Plants files, you can download them from [here](https://ondex.rothamsted.ac.uk/QTLNetMiner/releasenotes/)

It would not be wise to run this XML file on a laptop, it's best to use ondex-mini to run it on a server with about 15 to 20 GB of RAM. It is also not recommended to open the resulting network in Ondex, it's better to load the final OXL file into the QTLNetMiner software and then to interact with the network using the web interface.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Ondex version="3.0">
  <Workflow>
    <Graph name="memorygraph">
      <Arg name="GraphName">default</Arg>
      <Arg name="graphId">default</Arg>
    </Graph>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/organisms/Brassicaoleracea/Brassicaoleracea.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/references/Arabidopsis/Arabidopsis.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/references/Plants/Plants.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/homology/BioMart/Boleracea_Arabidopsis.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
      <Arg name="InputFile">qtlnetminer/homology/BioMart/Boleracea_Brapa.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Parser name="oxl">
       <Arg name="InputFile">qtlnetminer/homology/Decypher/Boleracea_Plants_Decypher_BlastP.oxl</Arg>
       <Arg name="graphId">default</Arg>
    </Parser>-->
    <Parser name="oxl">
       <Arg name="InputFile">qtlnetminer/homology/Decypher/Boleracea_Bnapus_Decypher_BlastP.oxl</Arg>
       <Arg name="graphId">default</Arg>
    </Parser>-->
    <Parser name="genericobo">
      <Arg name="OboType">GO</Arg>
      <Arg name="Obsoletes">false</Arg>
      <Arg name="InputFile">qtlnetminer/ontologies/gene_ontology.1_2.obo</Arg>
      <Arg name="graphId">default</Arg>
    </Parser>
    <Mapping name="lowmemoryaccessionbased">
      <Arg name="IgnoreAmbiguity">false</Arg>
      <Arg name="RelationType">collapse_me</Arg>
      <Arg name="WithinDataSourceMapping">true</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="ConceptClassRestriction">Protein</Arg>
      <Arg name="DataSourceRestriction">TAIR</Arg>
      <Arg name="DataSourceRestriction">UNIPROTKB</Arg>
      <Arg name="DataSourceRestriction">ENSEMBL_PLANTS</Arg>
    </Mapping>
    <Mapping name="lowmemoryaccessionbased">
      <Arg name="IgnoreAmbiguity">false</Arg>
      <Arg name="RelationType">collapse_me</Arg>
      <Arg name="WithinDataSourceMapping">false</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="ConceptClassRestriction">BioProc</Arg>
      <Arg name="ConceptClassRestriction">MolFunc</Arg>
      <Arg name="ConceptClassRestriction">CelComp</Arg>
      <Arg name="DataSourceRestriction">GO</Arg>
    </Mapping>
    <Mapping name="lowmemoryaccessionbased">
      <Arg name="IgnoreAmbiguity">false</Arg>
      <Arg name="RelationType">collapse_me</Arg>
      <Arg name="WithinDataSourceMapping">true</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="ConceptClassRestriction">Publication</Arg>
      <Arg name="ConceptClassRestriction">ProtDomain</Arg>
      <Arg name="ConceptClassRestriction">EC</Arg>
    </Mapping>
    <Transformer name="relationcollapser">
      <Arg name="CloneAttributes">true</Arg>
      <Arg name="CopyTagReferences">true</Arg>
      <Arg name="graphId">default</Arg>
      <Arg name="RelationType">collapse_me</Arg>
    </Transformer>
    <Mapping name="external2go">
      <Arg name="InputFile">qtlnetminer/ontologies/ec2go.txt</Arg>
      <Arg name="fromCV">EC</Arg>
      <Arg name="fromConceptClass">EC</Arg>
      <Arg name="graphId">default</Arg>
    </Mapping>
    <Mapping name="external2go">
      <Arg name="InputFile">qtlnetminer/ontologies/interpro2go.txt</Arg>
      <Arg name="fromCV">IPRO</Arg>
      <Arg name="fromConceptClass">ProtDomain</Arg>
      <Arg name="graphId">default</Arg>
    </Mapping>
    <Mapping name="external2go">
      <Arg name="InputFile">qtlnetminer/ontologies/pfam2go.txt</Arg>
      <Arg name="fromCV">PFAM</Arg>
      <Arg name="fromConceptClass">ProtDomain</Arg>
      <Arg name="graphId">default</Arg>
    </Mapping>
    <Export name="oxl">
      <Arg name="pretty">true</Arg>
      <Arg name="ExportIsolatedConcepts">true</Arg>
      <Arg name="GZip">true</Arg>
      <Arg name="ExportFile">qtlnetminer/xnets/brassnet/BrassOleNet_2015.oxl</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
    <Export name="graphinfo">
      <Arg name="ExportFile">qtlnetminer/xnets/brassnet/BrassOleNet_Report.xml</Arg>
      <Arg name="graphId">default</Arg>
    </Export>
  </Workflow>
</Ondex>
```

The final OXL (in this case named `qtlnetminer/xnets/brassnet/BrassOleNet_2015.oxl`) will be used in the KnetMiner server.

## This can be a separate wiki page explaining how to do all that with the Ondex Integrator

In this case, we'll use the Ondex plugin "FASTA and GFF3". Start Ondex using `bash ondex/runme.sh`, click on "Start a new graph", click on "Tools", and then "Integrator". As the plugin is currently "experimental" you cannot automatically see it - therefore, click on "Configure" in the Integrator window and remove the tick at "Show stable plugins only". Under "Parser", you should see three groups now: "Discontinued", "Stable" and "Experimental". Click on "Experimental" and double-click on "FASTA and GFF3". On the right side, you should now see two "steps": "New memory graph" and "FASTA and GFF3". This is the way workflows are handled, you can string as many steps together as you'd like.
Lastly in the Integrator Tool, open "Export" (first element in the list of plugins), open "Stable", and click "OXL Export". Set the "Export File" to something like `organisms/BrassicaOleracea/Gene_Protein/Gene_Protein.oxl`.

As you can see, the steps and plugins are the same. You can either run these steps in Ondex' Integrator by clicking "File -> Open" and opening the xml: