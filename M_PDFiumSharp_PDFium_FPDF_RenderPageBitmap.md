# PDFium.FPDF_RenderPageBitmap Method 
 

Render contents of a page to a device independent bitmap.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void FPDF_RenderPageBitmap(
	FPDF_BITMAP bitmap,
	FPDF_PAGE page,
	int start_x,
	int start_y,
	int size_x,
	int size_y,
	PageOrientations rotation,
	RenderingFlags flags
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />Handle to the device independent bitmap (as the output buffer). The bitmap handle can be created by <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create(Int32, Int32, Boolean)</a>.</dd><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a><br />Handle to the page.</dd><dt>start_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Left pixel position of the display area in bitmap coordinates.</dd><dt>start_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Top pixel position of the display area in bitmap coordinates.</dd><dt>size_x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Horizontal size (in pixels) for displaying the page.</dd><dt>size_y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Vertical size (in pixels) for displaying the page.</dd><dt>rotation</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br />\[Missing <param name="rotation"/> documentation for "M:PDFiumSharp.PDFium.FPDF_RenderPageBitmap(PDFiumSharp.Types.FPDF_BITMAP,PDFiumSharp.Types.FPDF_PAGE,System.Int32,System.Int32,System.Int32,System.Int32,PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)"\]</dd><dt>flags</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br /><a href="T_PDFiumSharp_RenderingFlags">None</a> for normal display, or combination of the Page Rendering flags defined above. With the <a href="T_PDFiumSharp_RenderingFlags">Annotations</a> flag, it renders all annotations that do not require user-interaction, which are all annotations except widget and popup annotations.</dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />[M:PDFiumSharp.PdfPage.Render(PDFiumSharp.PDFiumBitmap,System.,PDFiumSharp.PageOrientations,PDFiumSharp.RenderingFlags)]<br />