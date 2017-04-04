# PDFium.FPDFImageObj_SetBitmap Method (FPDF_PAGE[], FPDF_PAGEOBJECT, FPDF_BITMAP)
 

Set *bitmap* to *image_object*.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static bool FPDFImageObj_SetBitmap(
	FPDF_PAGE[] loadedPages,
	FPDF_PAGEOBJECT image_object,
	FPDF_BITMAP bitmap
)
```


#### Parameters
&nbsp;<dl><dt>loadedPages</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a>[]<br />All loaded pages, may be `null`.</dd><dt>image_object</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGEOBJECT">PDFiumSharp.Types.FPDF_PAGEOBJECT</a><br />Handle to an image object.</dd><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />Handle of the bitmap.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` on success.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="Overload_PDFiumSharp_PDFium_FPDFImageObj_SetBitmap">FPDFImageObj_SetBitmap Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />