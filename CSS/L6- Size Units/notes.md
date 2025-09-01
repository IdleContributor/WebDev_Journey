CSS Size Units:

	pixels (px) -> 	1/96 inch
					read physical pixel vs digital pixel
					also read ppi vs dpi.
	
	percentage-> (%), depends on parent element.
	
	view port width (vw) ->viewport is entire screen available
	view port height (vh)--^^^
	
	em(relative to parent font size)-> multiplies the size by 10 times of parent.
		if you write size of child as 10em and parent's size is 10px, child's size will be 10*10px.

		<!-- default size of text is 16px. -->

	rem-> 	relative to root element. defualt size is 16, so if i set font size = 5rem, size will be 80px(16*5).
			root-> <html lang="en">

BEST PRACTICE-> try not to use absolute units, as website should be good looking to every device wether small or big screen, so use relative units. We will learn as we progress further.

