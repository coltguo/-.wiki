### imtoken 提交代币流程
## 从主分支新建一个分支  
1. 先确定自己是否在主分支 `git branch -v ` 打星号的为当前分支  
2. 创建分支，已token为例,如果要创建一个token分支  git checkout -b token_name 
3. 按imtoken的要求把文件放到对应的目录 
4. 注意事项： initial_price 这个字典下的其他币种汇率注意格式,例如：`"ETH":"0.00166666 ETH",` 0.0001666666 ETH 中间有空格 
5. git add  添加的json文件和png文件 
5. git commit -m " " 
