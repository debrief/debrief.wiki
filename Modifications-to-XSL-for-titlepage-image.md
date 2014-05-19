Work in progress!!!



In Summer 2011 Carrions developed modifications to the DocBook XSL stylesheets in order to get the Debrief logo onto the front-cover of the user guide.

The modifications will need to be applied to future updates of the DocBook XSL stylesheets.

Here's a patch demonstrating the changes:

Index: fo/titlepage.templates.xml
===================================================================
--- fo/titlepage.templates.xml	(revision 3688)
+++ fo/titlepage.templates.xml	(working copy)
@@ -138,6 +138,7 @@
 	     space-before="&hsize5space;"
 	     font-weight="bold"
 	     font-family="{$title.fontset}"/>
+      <mediaobject/>
       <subtitle
 		text-align="center"
 		font-size="&hsize4;"
Index: fo/titlepage.templates.xsl
===================================================================
--- fo/titlepage.templates.xsl	(revision 3688)
+++ fo/titlepage.templates.xsl	(working copy)
@@ -1,5 +1,4 @@
-<?xml version="1.0"?>
-
+<?xml version="1.0" encoding="UTF-8"?>
 <xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:exsl="http://exslt.org/common" version="1.0" exclude-result-prefixes="exsl">
 
 <!-- This stylesheet was created by template/titlepage.xsl-->
@@ -412,6 +411,8 @@
     </xsl:when>
   </xsl:choose>
 
+  <xsl:apply-templates mode="book.titlepage.recto.auto.mode" select="bookinfo/mediaobject"/>
+  <xsl:apply-templates mode="book.titlepage.recto.auto.mode" select="info/mediaobject"/>
   <xsl:choose>
     <xsl:when test="bookinfo/subtitle">
       <xsl:apply-templates mode="book.titlepage.recto.auto.mode" select="bookinfo/subtitle"/>
@@ -530,6 +531,12 @@
 </fo:block>
 </xsl:template>
 
+<xsl:template match="mediaobject" mode="book.titlepage.recto.auto.mode">
+<fo:block xmlns:fo="http://www.w3.org/1999/XSL/Format" xsl:use-attribute-sets="book.titlepage.recto.style">
+<xsl:apply-templates select="." mode="book.titlepage.recto.mode"/>
+</fo:block>
+</xsl:template>
+
 <xsl:template match="subtitle" mode="book.titlepage.recto.auto.mode">
 <fo:block xmlns:fo="http://www.w3.org/1999/XSL/Format" xsl:use-attribute-sets="book.titlepage.recto.style" text-align="center" font-size="20.736pt" space-before="15.552pt" font-family="{$title.fontset}">
 <xsl:apply-templates select="." mode="book.titlepage.recto.mode"/>
@@ -5178,5 +5185,4 @@
   <xsl:apply-templates select="." mode="titlepage.mode"/>
 </xsl:template>
 
-</xsl:stylesheet>
-
+</xsl:stylesheet>
\ No newline at end of file

