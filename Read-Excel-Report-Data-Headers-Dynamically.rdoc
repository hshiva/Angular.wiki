public Dictionary<string, int> GetReportColunmNamesWithIndex(DataRowCollection excelReportDataTable,
            string firstColunmName)
        {
            var colDictionary = new Dictionary<string, int>();
            foreach (DataRow myRow in excelReportDataTable)
            {
                if ((myRow.ItemArray[0].ToString().Any() || myRow.ItemArray[1].ToString().Any()) &&
                    (myRow.ItemArray[0].ToString().ToLower().Trim() == firstColunmName.ToLower() ||
                     myRow.ItemArray[1].ToString().ToLower().Trim() == firstColunmName.ToLower()))
                {
                    // ReSharper disable once EmptyForStatement
                    for (int k = 0; k < myRow.ItemArray.Length; k++)
                    {
                        if (!colDictionary.ContainsKey(myRow.ItemArray[k].ToString()))
                            colDictionary.Add(myRow.ItemArray[k].ToString().Trim(), k);
                    }
                    break;
                }
            }
            return colDictionary;
        }