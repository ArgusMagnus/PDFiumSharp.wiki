# PdfPageCollection.Insert Method (Int32, PdfDocument, Int32[])
 

Imports pages of *sourceDocument* into the current <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a>.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public bool Insert(
	int index,
	PdfDocument sourceDocument,
	params int[] srcPageIndices
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /></dd><dt>sourceDocument</dt><dd>Type: <a href="T_PDFiumSharp_PdfDocument">PDFiumSharp.PdfDocument</a><br /></dd><dt>srcPageIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br /></dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_PDFiumSharp_PdfPageCollection">PdfPageCollection Class</a><br /><a href="Overload_PDFiumSharp_PdfPageCollection_Insert">Insert Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PDFium_FPDF_ImportPages">PDFium.FPDF_ImportPages(FPDF_DOCUMENT, FPDF_DOCUMENT, Int32, Int32[])</a><br />