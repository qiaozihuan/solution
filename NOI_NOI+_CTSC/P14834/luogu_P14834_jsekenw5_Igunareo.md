$ 1\le n \le 10^{18}$，啥也别说了，不要指望能在这题上搞任何子树直接修改的操作。

观察发现这棵树的高度挺小的，大概不超过 $10$，那么考虑每次在祖先上搞一些东西。

那大致就是每次修改时在当前节点打个 tag，然后对于祖先暴力修改。  
询问时根据当前节点的值，再向上把祖先上 tag 的贡献给补进来。

直接开数组一定会似的，拿 umap 存信息。

其实计算贡献的时候只需要知道整体或的值和子树大小，分讨奇偶情况就行了。

然后你会发现问题来了，需要 $O(1)$ 求出子树大小和祖先。

推一下，可以得出 $u$ 的父亲是 $\sqrt{2u-2}$ 或者 $\sqrt{2u-2}+1$，判一下哪个是对的就行了。

子树大小暴力计算每一层的节点数加起来，容易发现编号肯定是相连的，就是最右边的点编号减最左边的点编号加一，加上去之后再把左右界往下推。

这个搞法需要知道左右儿子，左儿子是 $\frac{u(u-1)}{2}+2$，右儿子是 $\frac{u(u+1)}{2}+1$，需要判是否存在左右儿子，容易炸长整型，所以就提前存下有儿子的最大节点得了。

差点喜提最劣解。

思路大致就是这些，具体细节太多了，我讲不明白，感觉还是上代码比较类人，反正这个码风和大量封装函数的写法应该谁都看得懂。
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
int n,q,m;
unordered_map<int,int>tag,val;
inline int Ls(int u){
    if(m&&u>m)return -1;
    return u*(u-1)/2+2;
}
inline int Rs(int u){
    if(m&&u>m)return -1;
    return min(n,u*(u+1)/2+1);
}
inline int Fa(int u){
    if(u==1)return 0;
    int v=sqrt(2*(u-1));
    if(!(Ls(v)<=u&&Rs(v)>=u))v++;
    return v;
}
inline int Sz(int u){
    int L=u,R=u,res=0;
    while(L!=-1){
        res+=R-L+1;
        L=Ls(L);
        if(R>=m)R=n;
        else R=Rs(R);
    }
    return res;
}
inline int add(int u,int v,int op){
    if(op)return u|v;
    else return u&(~v);
}
inline int query(int u){
    int siz=Sz(u),res=val[u];
    while(u){
        res=add(res,tag[u],siz&1);
        u=Fa(u);
    }
    return res;
}
inline void update(int u,int v){
    int siz=Sz(u),res=(add(query(u),v,siz&1)^query(u));
    u=Fa(u);
    while(u){
        val[u]^=res;
        u=Fa(u);
    }
    return;
}
signed main(){
    scanf("%lld%lld",&n,&q);
    m=Fa(n);
    while(q--){
        int op,u,v;
        scanf("%lld",&op);
        if(op==1){
            scanf("%lld%lld",&u,&v);
            update(u,v);
            tag[u]|=v;
        }
        else{
            scanf("%lld",&u);
            printf("%lld\n",query(u));
        }
    }
    return 0;
}
```
