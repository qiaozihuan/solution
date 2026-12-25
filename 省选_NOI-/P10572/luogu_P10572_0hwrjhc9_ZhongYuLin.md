先对题目进行一个整体把握。先考虑树怎么做。发现如果不是**任意路径**而是**简单路径**，我们很容易使用树剖进行解决。但是问题在于，树上都需要树剖了，那图上就大概率是不可做问题。于是得出结论：**可以是普通路径是一个重要性质**。

然后观察数据范围，发现只能是 $O(n\log n)$。列举图上的算法，发现大概率是并查集。想一想发现更对了。于是考虑使用并查集解决问题。

既然题目要求是合法括号路径，则路径总长必然是偶数。对于这样的问题，我们有经典的解法：将图拆为两层，一层为奇层，表示到该点时路径长为奇数；另一层为偶层，表示到该点时路径长为偶数。我们从奇层连向偶层，偶层连向奇层，显然这是一个二分图。我们将相邻的点全部合并，就可以判断是否存在长度为偶数的路径了。

考虑充分利用题目性质。注意到如果存在 ```((``` 这样的序列，我们可以反复刷取左括号，以确保前缀的合法性；同理，如果存在 ```))``` 这样的序列，我们可以反复刷取右括号，来确保其后的正确性。而且在前往**可达**刷取处的路径上，以左括号为例，显然必然形如 ```()()...()```，否则你不可能到达，或是不必要到达。于是，你返回主路径时也是合法的。而主路径应该也形如 ```()()...()```。于是就写几个并查集维护一下能否到达刷取处就好啦！

赛时代码（删去调试）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+3;
struct Edge{
    int nxt,to;
}e[N<<1];
int head[N];
int f1[N],f2[N],f3[N],f4[N];
int s1[N],s2[N],s3[N],s4[N];
//f1判断是否有无需刷取的路径
//f2判断是否有偶数长度的路径
//f3判断起点是否能到'(('
//f4判断终点是否能到'))'
int tot,n,m,q;
string s;
void add(int u,int v){
    e[++tot]={head[u],v};
    head[u]=tot;
}
int find1(int x){return f1[x]^x?f1[x]=find1(f1[x]):x;}
int find2(int x){return f2[x]^x?f2[x]=find2(f2[x]):x;}
int find3(int x){return f3[x]^x?f3[x]=find3(f3[x]):x;}
int find4(int x){return f4[x]^x?f4[x]=find4(f4[x]):x;}
void m1(int u,int v){u=find1(u);v=find1(v);if(u^v)f1[u]=v,s1[v]|=s1[u];}
void m2(int u,int v){u=find2(u);v=find2(v);if(u^v)f2[u]=v,s2[v]|=s2[u];}
void m3(int u,int v){u=find3(u);v=find3(v);if(u^v)f3[u]=v,s3[v]|=s3[u];}
void m4(int u,int v){u=find4(u);v=find4(v);if(u^v)f4[u]=v,s4[v]|=s4[u];}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(cin.tie(cout.tie(0)));
    cin>>n>>m>>q>>s;
    s="#"+s+s;
    for(int i=1;i<=n<<1;++i)f1[i]=f2[i]=f3[i]=f4[i]=i;
    for(int i=1;i<=m;++i){
        cin>>u>>v;
        add(u,v+n);add(u+n,v);
        add(v,u+n);add(v+n,u);
        m2(u,v+n);m2(v,u+n);
        if(s[u]!=s[v])m1(u,v+n),m1(v,u+n);
    }
    //以下两个循环敬请画图理解，口述难以讲清
    //一定看清楚是枚举到两倍！
    for(int x=1;x<=n<<1;++x){
        if(s[x]!=')')continue;
        int id=-1;
        for(int i=head[x];i;i=e[i].nxt){
            int y=e[i].to;
            if(s[y]=='('){
                if(id==-1)id=y;
                else m4(y,id);
            }else s3[find3(x)]=1,m3(x,y);
        }
    }
    for(int x=1;x<=n<<1;++x){
        if(s[x]!='(')continue;
        int id=-1;
        for(int i=head[x];i;i=e[i].nxt){
            int y=e[i].to;
            if(s[y]==')'){
                if(id==-1)id=y;
                else m3(y,id);
            }else s4[find4(x)]=1,m4(x,y);
        }
    }
    for(;q--;){
        cin>>x>>y;
        if(s[x]==')'||s[y]=='('||find2(x)!=find2(y+n)){putchar('0');continue;}
        if((s3[find3(y+n)]&&s4[find4(x)])||find1(x)==find1(y+n))putchar('1');
        else putchar('0');
    }puts("");
    return 0;
}//我永远喜欢赫默！
```
