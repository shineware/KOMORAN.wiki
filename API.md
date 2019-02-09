 ### Core API
`public Komoran(DEFAULT_MODEL modelType)`

`public Komoran(String modelPath)`

`public void setFWDic(String filename)`

`public void setUserDic(String userDic)`

`public KomoranResult analyze(String sentence)`

`public List<KomoranResult> analyze(List<String> sentences, int thread)`

 ### KomoranResult API
`public List<String> getNouns()`

`public List<String> getMorphesByTags(String... str)`

`public List<String> getMorphesByTags(Collection<String> targetPosCollection)`

`public String getPlainText()`

`public List<Token> getTokenList()`

`public List<Pair<String, String>> getList()`