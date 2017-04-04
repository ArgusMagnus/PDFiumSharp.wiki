# PDFium.FPDFBitmap_FillRect Method 
 

Fill a rectangle in a bitmap.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void FPDFBitmap_FillRect(
	FPDF_BITMAP bitmap,
	int left,
	int top,
	int width,
	int height,
	FPDF_COLOR color
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />The handle to the bitmap.</dd><dt>left</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The left position. Starting from 0 at the left-most pixel.</dd><dt>top</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The top position. Starting from 0 at the top-most line.</dd><dt>width</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Width in pixels to be filled.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Height in pixels to be filled.</dd><dt>color</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_COLOR">PDFiumSharp.Types.FPDF_COLOR</a><br />\[Missing <param name="color"/> documentation for "M:PDFiumSharp.PDFium.FPDFBitmap_FillRect(PDFiumSharp.Types.FPDF_BITMAP,System.Int32,System.Int32,System.Int32,System.Int32,PDFiumSharp.Types.FPDF_COLOR)"\]</dd></dl>

## Remarks
This function sets the color and (optionally) alpha value in the specified region of the bitmap. NOTE: If the alpha channel is used, this function does NOT composite the background with the source color, instead the background will be replaced by the source color and the alpha. If the alpha channel is not used, the alpha parameter is ignored.

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br /><a href="M_PDFiumSharp_PDFiumBitmap_FillRectangle">PDFiumBitmap.FillRectangle(Int32, Int32, Int32, Int32, FPDF_COLOR)</a><br /><a href="M_PDFiumSharp_PDFiumBitmap_Fill">PDFiumBitmap.Fill(FPDF_COLOR)</a><br />