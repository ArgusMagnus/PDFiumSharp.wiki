# PDFium.FPDFBitmap_Destroy Method 
 

Destroy a bitmap and release all related buffers.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void FPDFBitmap_Destroy(
	FPDF_BITMAP bitmap
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />Handle to the bitmap as returned by <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create(Int32, Int32, Boolean)</a>.</dd></dl>

## Remarks
This function will not destroy any external buffers provided when the bitmap was created.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />PDFiumBitmap.Dispose(FPDF_BITMAP)<br />