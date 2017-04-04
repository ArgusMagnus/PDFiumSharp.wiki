# PDFium.FPDFBitmap_Create Method 
 

Create a device independent bitmap (FXDIB).

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static FPDF_BITMAP FPDFBitmap_Create(
	int width,
	int height,
	bool hasAlpha
)
```


#### Parameters
&nbsp;<dl><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of pixels in width for the bitmap. Must be greater than 0.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of pixels in height for the bitmap. Must be greater than 0.</dd><dt>hasAlpha</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A value indicating whether the alpha channel is used.</dd></dl>

#### Return Value
Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">FPDF_BITMAP</a><br />The bitmap handle, or <a href="http://msdn2.microsoft.com/en-us/library/c61h0w61" target="_blank">Zero</a> if parameter error or out of memory.

## Remarks
The bitmap always uses 4 bytes per pixel. The first byte is always double word aligned. The byte order is BGRx (the last byte unused if no alpha channel) or BGRA. The pixels in a horizontal line are stored side by side, with the left most pixel stored first (with lower memory address). Each line uses width * 4 bytes. Lines are stored one after another, with the top most line stored first. There is no gap between adjacent lines. This function allocates enough memory for holding all pixels in the bitmap, but it doesn't initialize the buffer. Applications can use <a href="M_PDFiumSharp_PDFium_FPDFBitmap_FillRect">FPDFBitmap_FillRect(FPDF_BITMAP, Int32, Int32, Int32, Int32, FPDF_COLOR)</a> to fill the bitmap using any color.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PDFiumBitmap__ctor_1">PDFiumBitmap.PDFiumBitmap(Int32, Int32, Boolean)</a><br />