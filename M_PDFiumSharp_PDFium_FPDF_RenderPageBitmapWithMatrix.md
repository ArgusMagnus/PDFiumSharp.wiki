# PDFium.FPDF_RenderPageBitmapWithMatrix Method 
 

Render contents of a page to a device independent bitmap.

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static void FPDF_RenderPageBitmapWithMatrix(
	FPDF_BITMAP bitmap,
	FPDF_PAGE page,
	FS_MATRIX matrix,
	FS_RECTF clipping,
	RenderingFlags flags = RenderingFlags.None
)
```


#### Parameters
&nbsp;<dl><dt>bitmap</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_BITMAP">PDFiumSharp.Types.FPDF_BITMAP</a><br />Handle to the device independent bitmap (as the output buffer). The bitmap handle can be created by <a href="M_PDFiumSharp_PDFium_FPDFBitmap_Create">FPDFBitmap_Create(Int32, Int32, Boolean)</a>.</dd><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_Types_FPDF_PAGE">PDFiumSharp.Types.FPDF_PAGE</a><br />Handle to the page.</dd><dt>matrix</dt><dd>Type: <a href="T_PDFiumSharp_Types_FS_MATRIX">PDFiumSharp.Types.FS_MATRIX</a><br />The transform matrix.</dd><dt>clipping</dt><dd>Type: <a href="T_PDFiumSharp_Types_FS_RECTF">PDFiumSharp.Types.FS_RECTF</a><br />The rect to clip to.</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br /><a href="T_PDFiumSharp_RenderingFlags">None</a> for normal display, or combination of the Page Rendering flags defined above. With the <a href="T_PDFiumSharp_RenderingFlags">Annotations</a> flag, it renders all annotations that do not require user-interaction, which are all annotations except widget and popup annotations.</dd></dl>

## See Also


#### Reference
<a href="T_PDFiumSharp_PDFium">PDFium Class</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />