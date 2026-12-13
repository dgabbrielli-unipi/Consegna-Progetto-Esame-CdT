# STRUTTURA DELLA CARTELLA
• Farfalla_1877_3_10_ingiroperlitalia.xml, Farfalla_1877_3_11_recensionefanfaniarlia.xml, Farfalla_1877_3_5_bibliografia.xml: i tre file contenenti i tre articoli separati come richiesto dalle specifiche del progetto CoverLess.

• corpus.xml: il file da trasformare contenente lo stesso codice dei tre file suddetti riunito insieme tramite <teiCorpus>

• style.xsl: il file utilizzato per trasformare corpus.xml.

• output.html: il risultato ottenuto dalla trasformazione del file corpus.xml tramite style.xsl.

• style.css e script.js: per la grafica e l'interattività della pagina. In particolare, style.css è stato in parte preso dalla pagina web di CoverLess (https://coverless.cnr.it/)

# Importante
Per la trasformazione è stato utilizzato il seguente comando per risolvere l'errore di superamento del limite predefinito di espansioni delle entità XML/TEI: java "-Djdk.xml.entityExpansionLimit=100000" -jar Saxon-HE-12.x.jar -s:corpus.xml -xsl:style.xsl -o:output.html (modificare il comando con la propria versione di Saxon)
