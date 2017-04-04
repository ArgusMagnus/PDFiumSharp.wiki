# PDFium.FPDF_GetMetaText Method (FPDF_DOCUMENT, MetadataTags)
 

Get meta-data *tag* content from *document*.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string FPDF_GetMetaText(
	FPDF_DOCUMENT document,
	MetadataTags tag
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to the document.</dd><dt>tag</dt><dd>Type: <a href="T_PDFiumSharp_MetadataTags">PDFiumSharp.MetadataTags</a><br />The tag to retrieve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The meta-data.

## Remarks
For detailed explanations of these tags and their respective values, please refer to PDF Reference 1.6, section 10.2.1, 'Document Information Dictionary'.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="Overload_PDFiumSharp_PDFium_FPDF_GetMetaText">FPDF_GetMetaText Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PdfDocument_GetMetaText">PdfDocument.GetMetaText(MetadataTags)</a><br />

#### Other Resources
<a href="http://wwwimages.adobe.com/content/dam/Adobe/en/devnet/pdf/pdfs/PDF32000_2008.pdf" target="_blank">PDF Reference</a><br />