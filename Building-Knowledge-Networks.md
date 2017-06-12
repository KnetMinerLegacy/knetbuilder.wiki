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

We'll store the gff3 file and the peptides fasta file in `organisms/Maize/Gene-Protein`. Unzip these files if they are zipped. ??Important: Remove all lines of the gff3-file that are not of type "gene", i.e., remove "repeat_region", "CDS", "exon" etc.?? We now need to create a basic workflow that instructs Ondex-KnetBuilder to parse these two files and export into the Ondex Exchange Language (OXL). Here is how the workflow will look like:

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

  bash runme.sh knetminer-data/organisms/Maize/Gene-Protein/my_workflow.xml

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

Now let's add some protein domains. You can get domains from [BioMart](http://plants.ensembl.org/biomart/martview/b0290503aa21e7aa6465382793942ba3),  choose "Brassica oleracea". Click on "Features", de-select everything under "Gene Attributes" and select only "Protein stable ID". Open "Protein Domains" and select "InterPro ID", "InterPro short description" and "InterPro description". You'll see a few example rows. Click on "Results" in the top left corner and you'll see the beginning of the table, download the whole table using the "Go" button into `organisms/Brassicaoleracea/Protein_Domain/Protein_InterPro/Protein_InterPro.txt`.

You can (optionally) remove lines without InterPro domains using 

    awk '{if ($2 != "")  print}' Protein_Interpro.txt > Fixed_Protein_Interpro.txt
    mv Fixed_Protein_Interpro.txt Protein_Interpro.txt

The TAB file looks like this

```tab
Protein stable ID	Pfam ID	Interpro ID	Interpro Short Description	Interpro Description
GRMZM5G836994_P01	PF01348	IPR002866	Maturase_MatK	Maturase MatK
GRMZM5G836994_P01	PF01348	IPR024937	Domain_X	Domain X
GRMZM5G836994_P01	PF01348	IPR024942	Maturase_MatK_N	Maturase MatK, N-terminal domain
```
We'll use the Ondex TAB parser to load this data. We open the previous workflow and add a new data parsing step. The language used in the console is similar to Javascript, here is the code to create a graph out of the InterPro data:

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

The `tabParser2` is a generic tabular parser that can be easily configured. Here the 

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

## Connecting the sub-networks into one big network

At this stage, we have at least three networks - one linking genes to proteins, one linking proteins to PFam domains and one linking _B. oleracea_ proteins to InterPro domains. For ease of working we'll merge these three networks into one using XML:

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
      <Arg name="InputFile">qtlnetminer/organisms/Brassicaoleracea/Protein_Domain/Protein_InterPro/Protein_InterPro_fixed.oxl</Arg>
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
This will compare the names of all concepts/nodes in the network and merge them if they are identical. After running this XML either using Ondex-mini or Ondex, you have one network showing the PFam and InterPro domains for all proteins encoded by their respective genes.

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

Save that table under `homology/BioMart/Boleracea_Arabidopsis.txt`. At this point, it may be advisable to save the URL of the table you generated - on the BioMart page, click "URL" in the top right corner, and you'll get something like: 

```
http://plants.ensembl.org/biomart/martview?VIRTUALSCHEMANAME=plants_mart_26&ATTRIBUTES=boleracea_eg_gene.default.homologs.ensembl_peptide_id|boleracea_eg_gene.default.homologs.athaliana_eg_homolog_ensembl_peptide|boleracea_eg_gene.default.homologs.athaliana_eg_orthology_type|boleracea_eg_gene.default.homologs.athaliana_eg_homolog_perc_id|boleracea_eg_gene.default.homologs.athaliana_eg_homolog_perc_id_r1|boleracea_eg_gene.default.homologs.athaliana_eg_homolog_is_tree_compliant&FILTERS=&VISIBLEPANEL=resultspanel
```

Clicking on that URL should re-generate your table, useful for the future. **IMPORTANT**: as you can see, this URL uses the database "plants_mart_26". When BioMart updates its databases, the old versions seem to get deleted. So if you try to access this table in the feature and get an error, check which database version they've updated to (30? 33?) and replace the number in plants_mart_26 by the appropriate number. The link should then work again (of course, you will get slightly different results since the database has changed).

Let's load that table into Ondex. 
Here's the code to create a graph out of it:

```Javascript
p = new PathParser(getActiveGraph(), new DelimitedFileReader("qtlnetminer/homology/BioMart/Boleracea_Arabidopsis.txt", "\\t+",1));
c1 = p.newConceptPrototype(defAccession(0,"ENSEMBL_PLANTS",false), defDataSource("ENSEMBL_PLANTS"), defCC("Protein"));
c2 = p.newConceptPrototype(defAccession(1,"TAIR",false), defDataSource("TAIR"), defCC("Protein"));

p.newRelationPrototype(c1, c2, defRT("ortho"), defEvidence("EnsemblCompara"), defAttribute(2, "Homology_type", "TEXT", false), defAttribute(3, "%Identity_Arabidopsis", "NUMBER", false), defAttribute(4, "%Identity_Boleracea", "NUMBER", false), defAttribute(5, "Orthology_confidence", "NUMBER", false));

s = p.parse();
```

Change the path and the data accessions and sources to the ones you have for your data, this should work for _Brassica_ (new concept prototype called c1) and _Arabidopsis_ (c2). If you've used exactly the same order of columns like the above table, then you don't need to change anything in the creation of the new relation prototype. This will run for about 30s on any regular laptop and create a new graph.

Use Ondex' Keyword filter field on the top right to search for any single gene and see if the graph was created correctly (are the nodes named correctly? Is there a connection between the _Arabidopsis_ nodes and the _Brassica_ nodes?). If everything looks OK, export the graph using "File -> Save graph as.." to `homology/BioMart/Boleracea_Arabidopsis.oxl`. It's also advisable to copy/paste the above piece of code into something like `homology/BioMart/Boleracea_Arabidopsis_console.txt` for later. You've now finished your very first graph!

Let's repeat the same thing using homology to _Brassica rapa_: Use the _Brassica oleracea_ dataset, click "Protein stable IDs", and click _Brassica rapa_'s "Homology type", "% identity", "Brassica rapa % identity" and "Orthology confidence [0 low, 1 high]". You'll get a similar table to the above one, export it to tab-delimited text-file in `homology/BioMart/Boleracea_Brapa.txt`, delete the empty lines, and load it into Ondex using slightly changed code to the above:

```Javascript
p = new PathParser(getActiveGraph(), new DelimitedFileReader("qtlnetminer/homology/BioMart/Boleracea_Brapa.txt", "\\t+",1));
c1 = p.newConceptPrototype(defAccession(0,"ENSEMBL_PLANTS",false), defDataSource("ENSEMBL_PLANTS"), defCC("Protein"));
c2 = p.newConceptPrototype(defAccession(1,"ENSEMBL_PLANTS",false), defDataSource("ENSEMBL_PLANTS"), defCC("Protein"));

p.newRelationPrototype(c1, c2, defRT("ortho"), defEvidence("EnsemblCompara"), defAttribute(2, "Homology_type", "TEXT", false), defAttribute(3, "%Identity_Brapa", "NUMBER", false), defAttribute(4, "%Identity_Boleracea", "NUMBER", false), defAttribute(5, "Orthology_confidence", "NUMBER", false));
s = p.parse();
```

As you can see, the column names have changed. Save the code in `homology/BioMart/Boleracea_Brapa_console.txt`, save the graph in `homology/BioMart/Boleracea_Brapa.oxl`.

OPTIONAL: Depending on the organism you use, you can load as many homologies as you'd like in this step.

### Decypher

This folder contains homologies based on Decypher BLAST runs. You can also use "standard" BLAST here as long as you slightly change the code used in Ondex. For this example, we'll describe a Decypher run against the _Brassica napus_ Darmor proteins from [Genoscope](http://www.genoscope.cns.fr/brassicanapus/data/Brassica_napus.annotation_v5.pep.fa.gz). After running Decypher, we received a table like this:

```
QUERYLOCUS      TARGETLOCUS     SCORE   SIGNIFICANCE    PERCENTALIGNMENT        PERCENTQUERY    PERCENTTARGET   QUERYSTART      QUERYEND        TARGETSTART     TARGETEND       QUERYLENGTH     TARGETLENGTH    ALIGNMENTLENGTH
Bo00285s010.1   GSBRNA2T00118962001     326.25  6.4e-089        40      33      29      110     574     114     577     575     657     475
Bo00285s020.1   GSBRNA2T00102232001     162.15  8.0e-040        65      25      12      1       126     1       130     333     680     131
Bo00285s050.1   GSBRNA2T00088828001     142.12  5.3e-034        90      28      22      82      157     27      102     240     301     76
(etc.)
```

Again, save the table with BLAST results as `homology/Decypher/Boleracea_Bnapus_Decypher_BlastP.tab`. We will use all of this information to connect the concepts in the knowledge graph, this is the script to import the above table into Ondex using the Ondex console:

```Javascript
pp = new PathParser(getActiveGraph(), new DelimitedFileReader("qtlnetminer/homology/Decypher/Boleracea_Bnapus_Decypher_BlastP.tab", "\\t+", 1));

c1 = pp.newConceptPrototype(defAccession(0,"ENSEMBL_PLANTS",false), defDataSource("ENSEMBL_PLANTS"), defCC("Protein"));
c2 = pp.newConceptPrototype(defAccession(1,"GENOSCOPE",false), defDataSource("GENOSCOPE"), defCC("Protein"));

pp.newRelationPrototype(c1, c2, defRT("h_s_s"), defEvidence("Decypher_Terra-BlastP")
, defAttribute(2, "SCORE", "NUMBER", false)
, defAttribute(3, "E-VALUE", "NUMBER", false)
, defAttribute(4, "PERCENTALIGNMENT", "NUMBER", false)
, defAttribute(5, "PERCENTQUERY", "NUMBER", false)
, defAttribute(6, "PERCENTTARGET", "NUMBER", false)
, defAttribute(7, "QUERYSTART", "NUMBER", false)
, defAttribute(8, "QUERYEND", "NUMBER", false)
, defAttribute(9, "TARGETSTART", "NUMBER", false)
, defAttribute(10, "TARGETEND", "NUMBER", false)
, defAttribute(11, "QUERYLENGTH", "NUMBER", false)
, defAttribute(12, "TARGETLENGTH", "NUMBER", false)
, defAttribute(13, "ALIGNMENTLENGTH", "NUMBER", false)
);

s = pp.parse();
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

In GUI

In this case, we'll use the Ondex plugin "FASTA and GFF3". Start Ondex using `bash ondex/runme.sh`, click on "Start a new graph", click on "Tools", and then "Integrator". As the plugin is currently "experimental" you cannot automatically see it - therefore, click on "Configure" in the Integrator window and remove the tick at "Show stable plugins only". Under "Parser", you should see three groups now: "Discontinued", "Stable" and "Experimental". Click on "Experimental" and double-click on "FASTA and GFF3". On the right side, you should now see two "steps": "New memory graph" and "FASTA and GFF3". This is the way workflows are handled, you can string as many steps together as you'd like.
Lastly in the Integrator Tool, open "Export" (first element in the list of plugins), open "Stable", and click "OXL Export". Set the "Export File" to something like `organisms/BrassicaOleracea/Gene_Protein/Gene_Protein.oxl`.

As you can see, the steps and plugins are the same. You can either run these steps in Ondex' Integrator by clicking "File -> Open" and opening the xml: