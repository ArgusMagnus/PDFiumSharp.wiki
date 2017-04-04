# PDFium.FPDF_LoadCustomDocument Method 
 

Load PDF document from a custom access descriptor.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_DOCUMENT FPDF_LoadCustomDocument(
	FPDF_FILEREAD fileRead,
	string password
)
```


#### Parameters
&nbsp;<dl><dt>fileRead</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_FILEREAD">PDFiumSharp.Types.FPDF_FILEREAD</a><br />A structure for accessing the file.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional password for decrypting the PDF file.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">FPDF_DOCUMENT</a><br />A handle to the loaded document, or NULL on failure.

## Remarks

The application must keep the file resources valid until the PDF document is closed. The loaded document can be closed with FPDF_CloseDocument.

If PDFium is built with the XFA module, the application should call [!:FPDF_LoadXFA] function after the PDF document loaded to support XFA fields defined in the fpdfformfill.h file.


## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PdfDocument__ctor_2">PdfDocument.PdfDocument(Stream, Int32, String)</a><br />