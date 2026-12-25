借鉴了一些大佬的思路，写篇题解回顾一下。

## 思路

有很多牌，需要按照题目中的方式洗牌，但正着做太麻烦了，考虑换个方向，从加入临时堆变成移出临时堆。

每次从 $i\to p_i$ 转移，~~这种题其实挺套路的~~，可以使用倍增预处理后询问时查找。

#### 为什么可以使用倍增？

因为从一个位置跳到一个位置，下一次相当于这一次操作的当前位置操作，例如：

第一次操作：$i\to p_i$，$p_i\to p_{p_i}$

第二次操作：$i\to p_{p_i}$

可以发现第二次操作的 $i$ 转移到的位置可以由第一次的 $p_i$ 转移过来，这不就是倍增吗？

因此我们设 $to_{i,k}$ 表示从第 $i$ 个位置，跳 $2^k$ 步可以到达的位置，转移如下：

$$to_{i,k}=to_{to_{i,k-1},k-1}$$

时间复杂度 $O(m\log n+q\log n)$。

## 代码

```cpp
void init(){
    for(int i=1;i<=m;i++)to[m-p[i]+1][0]=m-i;
    for(int k=1;k<=30;k++)
        for(int i=1;i<=m;i++)
            to[i][k]=to[to[i][k-1]][k-1];
}
inline int query(int q){
    int pos=(q<=m?m-1:q-1);
    q=min(q,m);
    for(int k=30;k>=0;k--)
        if(pos+(1<<k)<=n&&to[q][k]){
            pos+=(1<<k);
            q=to[q][k];
        }
    return n-(pos<n?pos+1:pos)+m-(pos<n?0:q);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m>>Q;
    for(int i=1;i<=m;i++)cin>>p[i];
    init();
    while(Q--){
        int q,pos;
        cin>>q;
        cout<<query(q)<<"\n";
    }
    return 0;
}
```
