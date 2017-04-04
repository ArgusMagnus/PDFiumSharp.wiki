# PDFium.FPDF_LoadPage Method 
 

Load a page inside the document.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_PAGE FPDF_LoadPage(
	FPDF_DOCUMENT document,
	int page_index
)
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">PDFiumSharp.Types.FPDF_DOCUMENT</a><br />Handle to document.</dd><dt>page_index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero-based index of the page.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">FPDF_PAGE</a><br />A handle to the loaded page, or NULL if page load fails.

## Remarks
The loaded page can be closed using FPDF_ClosePage.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />[!:PdfPageCollection[int]]<br /><a href="P_PDFiumSharp_PdfDocument_Pages">PdfDocument.Pages</a><br />