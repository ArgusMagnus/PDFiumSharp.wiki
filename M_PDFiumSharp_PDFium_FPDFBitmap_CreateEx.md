# PDFium.FPDFBitmap_CreateEx Method 
 

Create a device independent bitmap (FXDIB).

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_BITMAP FPDFBitmap_CreateEx(
	int width,
	int height,
	BitmapFormats format,
	IntPtr first_scan,
	int stride
)
```


#### Parameters
&nbsp;<dl><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of pixels in width for the bitmap. Must be greater than 0.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of pixels in height for the bitmap. Must be greater than 0.</dd><dt>format</dt><dd>Type: <a href="T_PDFiumSharp_BitmapFormats">PDFiumSharp.BitmapFormats</a><br />\[Missing <param name="format"/> documentation for "M:PDFiumSharp.PDFium.FPDFBitmap_CreateEx(System.Int32,System.Int32,PDFiumSharp.BitmapFormats,System.IntPtr,System.Int32)"\]</dd><dt>first_scan</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />A pointer to the first byte of the first line if using an external buffer. If this parameter is <a href="http://msdn2.microsoft.com/en-us/library/c61h0w61" target="_blank">Zero</a> then the a new buffer will be created.</dd><dt>stride</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes for each scan line, for external buffer only.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">FPDF_BITMAP</a><br />The bitmap handle, or <a href="http://msdn2.microsoft.com/en-us/library/c61h0w61" target="_blank">Zero</a> if parameter error or out of memory.

## Remarks
Similar to <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create(Int32, Int32, Boolean)</a> function, but allows for more formats and an external buffer is supported. The bitmap created by this function can be used in any place that a handle is required. If an external buffer is used, then the application should destroy the buffer by itself. <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Destroy">FPDFBitmap_Destroy(FPDF_BITMAP)</a> function will not destroy the buffer.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PDFiumBitmap__ctor">PDFiumBitmap.PDFiumBitmap(Int32, Int32, BitmapFormats, IntPtr, Int32)</a><br />