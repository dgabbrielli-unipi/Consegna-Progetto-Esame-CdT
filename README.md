# STRUTTURA DELLA CARTELLA
• Farfalla_1877_3_10_ingiroperlitalia.xml, Farfalla_1877_3_11_recensionefanfaniarlia.xml, Farfalla_1877_3_5_bibliografia.xml: i tre file contenenti i tre articoli separati come richiesto dalle specifiche del progetto CoverLess.
• corpus.xml: il file da trasformare.
• style.xsl: il file utilizzato per trasformare corpus.xml.
• output.html: il risultato ottenuto dalla trasformazione del file corpus.xml tramite style.xsl.

Per la trasformazione è stato utilizzato il seguente comando: java "-Djdk.xml.entityExpansionLimit=100000" -jar Saxon-HE-10.6.jar -s:corpus.xml -xsl:style.xsl -o:output.html
