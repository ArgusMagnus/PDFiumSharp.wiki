# PdfPage Class
 

\[Missing <summary> documentation for "T:PDFiumSharp.PdfPage"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_PDFiumSharp_Types_NativeWrapper_1">PDFiumSharp.Types.NativeWrapper</a>(<a href="T_PDFiumSharp_Types_FPDF_PAGE">FPDF_PAGE</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;PDFiumSharp.PdfPage<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class PdfPage : NativeWrapper<FPDF_PAGE>
```

The PdfPage type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Document">Document</a></td><td>
Gets the <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a> which contains the page.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_Handle">Handle</a></td><td>
Handle which can be used with the native <a href="T_PDFiumSharp_PDFium">PDFium</a> functions.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Height">Height</a></td><td>
Gets the page height (excluding non-displayable area) measured in points. One point is 1/72 inch(around 0.3528 mm).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Index">Index</a></td><td>
Gets the zero-based index of the page in the <a href="P_PDFiumSharp_PdfPage_Document">Document</a></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> was already called on this instance.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Orientation">Orientation</a></td><td>
Gets the page orientation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Size">Size</a></td><td>
Gets the page width and height (excluding non-displayable area) measured in points. One point is 1/72 inch(around 0.3528 mm).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPage_Width">Width</a></td><td>
Gets the page width (excluding non-displayable area) measured in points. One point is 1/72 inch(around 0.3528 mm).</td></tr></table>&nbsp;
<a href="#pdfpage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPage_DeviceToPage">DeviceToPage</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPage_Flatten">Flatten</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPage_PageToDevice">PageToDevice</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPage_Render">Render(PDFiumBitmap, PageOrientations, RenderingFlags)</a></td><td>
Renders the page to a <a href="T_PDFiumSharp_PDFiumBitmap">PDFiumBitmap</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPage_Render_1">Render(PDFiumBitmap, ValueTuple(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#pdfpage-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsGdiPlus_Render">Render(Bitmap, PageOrientations, RenderingFlags)</a></td><td>Overloaded.  
Renders the page to a <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
 (Defined by <a href="T_PDFiumSharp_RenderingExtensionsGdiPlus">RenderingExtensionsGdiPlus</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsWpf_Render">Render(WriteableBitmap, PageOrientations, RenderingFlags)</a></td><td>Overloaded.  
Renders the page to a <a href="http://msdn2.microsoft.com/en-us/library/aa347331" target="_blank">WriteableBitmap</a>
 (Defined by <a href="T_PDFiumSharp_RenderingExtensionsWpf">RenderingExtensionsWpf</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsXwt_Render">Render(BitmapImage, PageOrientations, RenderingFlags)</a></td><td>Overloaded.  
Renders the page to a BitmapImage
 (Defined by <a href="T_PDFiumSharp_RenderingExtensionsXwt">RenderingExtensionsXwt</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsGdiPlus_Render_1">Render(Bitmap, ValueTuple(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)</a></td><td>Overloaded.   (Defined by <a href="T_PDFiumSharp_RenderingExtensionsGdiPlus">RenderingExtensionsGdiPlus</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsWpf_Render_1">Render(WriteableBitmap, ValueTuple(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)</a></td><td>Overloaded.   (Defined by <a href="T_PDFiumSharp_RenderingExtensionsWpf">RenderingExtensionsWpf</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_PDFiumSharp_RenderingExtensionsXwt_Render_1">Render(BitmapImage, ValueTuple(Int32, Int32, Int32, Int32), PageOrientations, RenderingFlags)</a></td><td>Overloaded.   (Defined by <a href="T_PDFiumSharp_RenderingExtensionsXwt">RenderingExtensionsXwt</a>.)</td></tr></table>&nbsp;
<a href="#pdfpage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />