**bpchar**
Two unknown literals are resolved to text by default, allowing the || operator to be resolved as text concatenation. Then the text result of the operator is converted to bpchar (“blank-padded char”, the internal 
name of the character data type) to match the target column type. 

`select n'233' as num;  //bpchar type

select '233'::bpchar as num;   //bpchar type

select '233' as num;   //text`

VARCHAR(n) varchar 指定了最大长度，变长字符串，不足定义长度的部分不补齐。
CHAR(n) bpchar 定长字符串，实际数据不足定义长度时，以空格补齐。
TEXT text 没有特别的上限限制（仅受行的最大长度限制）

Note: 
1."::" represents for type cast, converting the data on the left to the data type defined on the right
2. When check the length of char or bpchar using catalog table, like information_schema.columns or pg_type,1 byte left (4 characters) is reserved for string terminator. Hence, it's safe to substract 4 from the result for types char and varchar to investigate the matter further, refer to view definition of information_schema.columns.