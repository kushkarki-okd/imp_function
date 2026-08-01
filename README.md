# imp_function
pandas 
read the csvfile    = data=pd.read_csv()
veiwing the data from top or head = data.head() based on requirement like head(10) to see first 10 rows
and to see the data from the button = data.tail() 
to see the columns = data.columns
to see the information such as number of rows columns missing values data types rw memory use = data.info()
to see the summary statics such as mean median max sd QD = data.describe()
to see the shape means rows and columns = data.shape
to see the total number of null value  = data.is_null().sum()
to see and remove the duplicate value data.duplicated().sum() ani data.drop_duplicates()
in order to select the single and muntiple columns data["age"] and data[["age","name"]]
to find the unique value example male Male m f female Female FEMALE so on = data["gender"].unique() and also their value count such as how many m and f ani female are available are the re vanera so for that =  data["gender"].value_counts()
to rename the column name = data.rename({
"region":"REGION"
}) ani to remove the column = data.drop(columns=["Name"])
filling the missing values with mean hai tw data["age"]=data["age"].fillna(data["age"].mean())
in order to replace the value = data["gender"]=data["gender"].replace({
"m":"male",
"FEMALE":"female"
})



