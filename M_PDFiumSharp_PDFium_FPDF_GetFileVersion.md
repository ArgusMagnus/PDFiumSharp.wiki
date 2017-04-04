# PDFium.FPDF_GetFileVersion Method 
 

Get the file version of the given PDF document.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static bool FPDF_GetFileVersion(
	FPDF_DOCUMENT doc,
	out int fileVersion
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to a document.</dd><dt>fileVersion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The PDF file version. File version: 14 for 1.4, 15 for 1.5, ...</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if succeeds, false otherwise.

## Remarks
If the document was created by <a href="M_PDFiumSharp_PDFium_FPDF_CreateNewDocument">FPDF_CreateNewDocument()</a>, then this function will always fail.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="P_PDFiumSharp_PdfDocument_FileVersion">PdfDocument.FileVersion</a><br />