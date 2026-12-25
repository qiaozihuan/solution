这里直接讲正解。  
之前的题解已经把规则和部分策略讲的很好了，这里不再赘述。  
这里主要介绍另一种更简单（duo te pan）的方法：  
首先先手在远离边界的位置挨着放两个棋子，后手只能在这两个棋子的两侧各放置一个，否则先手直接获胜。  
如果后手这两个棋子在同一直线上，先手可以考虑在另一侧换方向连续挨着放置两个，然后会出现如图所示的情况，后手只能放置两个棋，先手必胜。  
![](https://cdn.luogu.com.cn/upload/image_hosting/y2wfzvxv.png)  
如果后手两个棋子不在同一直线上，那么顺着最初的方向，间隔一格再放置两个棋子，后手本质上只有两种选择，如图所示。  
![](https://cdn.luogu.com.cn/upload/image_hosting/zn24e28f.png)  
![](https://cdn.luogu.com.cn/upload/image_hosting/ubm42n69.png)  
对于第一种情形，还是顺着这个方向如图所示放置，然后发现先手必胜。  
![](https://cdn.luogu.com.cn/upload/image_hosting/xnd8vt95.png)  
对于第二种情形，延续前面的放置方法，由于不能像刚才的情况一样，故后手只有一种放置方法，如图所示。  
![](https://cdn.luogu.com.cn/upload/image_hosting/xu5qvp03.png)  
接着有玄学的方法，如图所示。  
![](https://cdn.luogu.com.cn/upload/image_hosting/y81f35xk.png)  
![](https://cdn.luogu.com.cn/upload/image_hosting/pk5qsu3t.png)  
由于代码冗长却全特判，无撰写难度，故这里不给出。
