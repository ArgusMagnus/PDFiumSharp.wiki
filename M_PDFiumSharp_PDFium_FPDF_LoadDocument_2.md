# PDFium.FPDF_LoadDocument Method (String, String)
 

Open and load a PDF document.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_DOCUMENT FPDF_LoadDocument(
	string file_path,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>file_path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path to the PDF file (including extension).</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string used as the password for the PDF file. If no password is needed, <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a> or `null` can be used.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">FPDF_DOCUMENT</a><br />A handle to the loaded document, or NULL on failure.

## Remarks
Loaded document can be closed by <a href="M_PDFiumSharp_PDFium_FPDF_CloseDocument">FPDF_CloseDocument(FPDF_DOCUMENT)</a>. If this function fails, you can use <a href="M_PDFiumSharp_PDFium_FPDF_GetLastError">FPDF_GetLastError()</a> to retrieve the reason why it failed.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="Overload_PDFiumSharp_PDFium_FPDF_LoadDocument">FPDF_LoadDocument Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PdfDocument__ctor_3">PdfDocument.PdfDocument(String, String)</a><br />