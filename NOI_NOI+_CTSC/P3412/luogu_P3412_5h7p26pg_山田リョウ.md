~~忘写了个回撤导致调了一晚上是不是还挺值得纪念的，某人简直是唐完了，太不牛了。~~

首先先将答案乘上 $n^2$ 转为求 $\sum\limits_{s,t}\operatorname{E}(\operatorname{dis}(s,t))$。

考虑对于终点为 $t$ 的情况，我们不妨将其设为根，设 $f_i=\operatorname{E}(\operatorname{dis}(i,t))$，则有

$$f_u=\begin{cases}0\quad&u=t\\\frac{\sum\limits_{(u,v)\in E}f_v}{\operatorname{deg}(u)}\quad&u\ne t\end{cases}$$

于是想要大力消元，但是复杂度爆了怎么办？？？

~~常见套路好像差分掉但是我不会。~~

考虑到在叶子结点的方程是一个二元的，变量分别为自己和父亲，于是考虑向上更新时代入进父亲的方程把自己消掉即可，这样可以求出每个非根结点和父亲的 $f$ 的一次函数关系。

进一步的，再维护个 $s_u=ax+b$ 表示当 $f_u=x$ 时子树中的 $f$ 之和，这样就可以继续换根跑出来对于所有的 $t$ 了。

```cpp
#include<stdio.h>
#include<vector>
const int p=998244353;
int sum(int a,int b,int P=p){return (P-a)>b?a+b:b-(P-a);}
int dif(int a,int b,int P=p){return a<b?P-(b-a):a-b;}
int pro(int a,int b,int P=p){return (long long)a*b%P;}
int pow(int a,int b,int P=p){int res=1;for(;b;b>>=1,a=pro(a,a,P))if(b&1)res=pro(res,a,P);return res;}
std::vector<int>edge[100001];
struct func{
    int k,c;
    func&operator+=(const func&o){return k=sum(k,o.k),c=sum(c,o.c),*this;}
    func operator+(const func&o)const{return {sum(k,o.k),sum(c,o.c)};}
    func&operator-=(const func&o){return k=dif(k,o.k),c=dif(c,o.c),*this;}
    func operator-(const func&o)const{return {dif(k,o.k),dif(c,o.c)};}
    func operator*(const func&o)const{return {pro(k,o.k),sum(pro(k,o.c),c)};}
    func inv()const{int t=pow(k,p-2);return {t,dif(0,pro(c,t))};}
}f[100001],s[100001];
void dfs1(int u,int fa){
    f[u]={(int)edge[u].size(),p-(int)edge[u].size()},s[u]={1,0};
    for(const auto&v:edge[u])
        if(v!=fa)
            dfs1(v,u),f[u]-=f[v],s[u]+=s[v]*f[v];
    if(fa)f[u]=f[u].inv();
}
int res;
void dfs2(int u,int fa){
    res=sum(res,s[u].c);
    for(const auto&v:edge[u])
        if(v!=fa){
            func a=s[u],b=s[v],c=f[u],d=f[v];
            s[u]-=s[v]*f[v],f[u]+=f[v],f[u]=f[u].inv();
            f[v]=f[v].inv(),f[v]-=f[u],s[v]+=s[u]*f[u];
            dfs2(v,u);
            s[u]=a,s[v]=b,f[u]=c,f[v]=d;
        }
}
int main(){
    int n;
    scanf("%d",&n);
    for(int i=1,u,v;i<n;++i)
        scanf("%d%d",&u,&v),edge[u].push_back(v),edge[v].push_back(u);
    dfs1(1,0),dfs2(1,0);
    printf("%d",pro(res,pow(n,p-3)));
    return 0;
}
```
