function doGet() {
  return HtmlService.createHtmlOutputFromFile('Index')
    .setTitle('注文・調達状況ダッシュボード')
    .addMetaTag('viewport', 'width=device-width, initial-scale=1');
}

// サーバー側でデータを安全に取得する関数（CORS対策）
function getSpreadsheetData(url) {
  try {
    var ss = url ? SpreadsheetApp.openByUrl(url) : SpreadsheetApp.getActiveSpreadsheet();
    var sheet = ss.getActiveSheet();
    var data = sheet.getDataRange().getValues();
    return {
      success: true,
      fields: data[0],
      data: data
    };
  } catch (e) {
    return {
      success: false,
      error: e.toString()
    };
  }
