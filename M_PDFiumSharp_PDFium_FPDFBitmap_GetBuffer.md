# PDFium.FPDFBitmap_GetBuffer Method 
 

Get data buffer of a bitmap.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static IntPtr FPDFBitmap_GetBuffer(
	FPDF_BITMAP bitmap
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />Handle to the bitmap as returned by <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create(Int32, Int32, Boolean)</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />The pointer to the first byte of the bitmap buffer.

## Remarks
The stride may be more than width * number of bytes per pixel Applications can use this function to get the bitmap buffer pointer, then manipulate any color and/or alpha values for any pixels in the bitmap. The data is in BGRA format. Where the A maybe unused if alpha was not specified.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="P_PDFiumSharp_PDFiumBitmap_Scan0">PDFiumBitmap.Scan0</a><br />