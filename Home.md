# 使用步骤
1. 将自己的实体实现ITreeNode接口，实现其中的方法，将值return回去。
2. 创建对象
```
Tree tree = new Tree(list);
```  
list为数据库中查询出来的对象集合  
3. 使用tree.getRoot()方法获取tree结构。
4. 转成json的时候，需要去掉parent和allChildren这两个属性中的值，否则生成的json会很大

Demo请查看test目录下的TreeTest类