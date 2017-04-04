# RenderingExtensionsWpf.Render Method (PdfPage, WriteableBitmap, PageOrientations, RenderingFlags)
 

Renders the page to a <a href="http://msdn2.microsoft.com/en-us/library/aa347331" target="_blank">WriteableBitmap</a>

**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp.Wpf (in PDFiumSharp.Wpf.dll) Version: 0.1.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Render(
	this PdfPage page,
	WriteableBitmap renderTarget,
	PageOrientations orientation = PageOrientations.Normal,
	RenderingFlags flags = RenderingFlags.None
)
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="T_PDFiumSharp_PdfPage">PDFiumSharp.PdfPage</a><br />The page which is to be rendered.</dd><dt>renderTarget</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/aa347331" target="_blank">System.Windows.Media.Imaging.WriteableBitmap</a><br />The bitmap to which the page is to be rendered.</dd><dt>orientation (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_PageOrientations">PDFiumSharp.PageOrientations</a><br />The orientation at which the page is to be rendered.</dd><dt>flags (Optional)</dt><dd>Type: <a href="T_PDFiumSharp_RenderingFlags">PDFiumSharp.RenderingFlags</a><br />The flags specifying how the page is to be rendered.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_PDFiumSharp_PdfPage">PdfPage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_PDFiumSharp_RenderingExtensionsWpf">RenderingExtensionsWpf Class</a><br /><a href="Overload_PDFiumSharp_RenderingExtensionsWpf_Render">Render Overload</a><br /><a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />