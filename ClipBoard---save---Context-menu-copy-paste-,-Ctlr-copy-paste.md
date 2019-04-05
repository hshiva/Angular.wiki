Typescript :
private copyToClipboard(text: string) {
		//create a textarea, put text in there and call copy
		const textarea = document.createElement('textarea');
		$(textarea).addClass('k-spreadsheet-clipboard').val(text).appendTo(document.body).focus().select();
		document.execCommand('copy');
		$(textarea).remove();
	}