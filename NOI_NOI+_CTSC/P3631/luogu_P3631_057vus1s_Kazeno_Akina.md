纪念一下自己第一道独立完成的非网络流紫。

看到要求，感觉这个“要求 $2\times 2$ 方格内的红格子数量为 $1$ 或 $3$”很奇怪。

于是考虑转化限制。观察举例可以发现，这其实就是说，记 $k_{i,j}$ 表示网格第 $i$ 行第 $j$ 列与第 $i+1$ 行第 $j$ 列颜色是否相同，那么 $\forall 1\le i < m,\ k_{i,j} \not =k_{i+1,j}$。

然后考虑这个 **上下相邻** 的特殊做法能不能拓展。发现在确定第 $i$ 列的任意一个格子之后，这一列的所有数就都可以被这一个格子异或一段 $k_{i,j}$ 得到。

因此这个东西可以非常方便地拓展。具体地，考虑使用扩展域并查集维护。当 $i$ 与 $j$ 在同一父亲下时，代表第 $i$ 行与第 $j$ 行在奇数列取值相同、偶数列取值相反；而若 $i$ 与 $j+n$ 在同一父亲下，代表第 $i$ 行与第 $j$ 行在偶数列取值相同、奇数列取值相反。

$merge$ 操作只需在每一列下做即可，最后的答案是 $2^{free}\times 2^{cnt-1}$，其中 $free$ 指没有任何钦定颜色的列的数量，$cnt$ 指相关联的行一共分为几种（比如 $1,2,3$ 行相互关联，$4,6$ 行相互关联，第 $7$ 行独立，那此时 $free$ 就是 $3$）。当然判断 $0$ 也非常容易，在 $merge$ 做完之后查一遍是否不存在 $i$ 使得 $find(i)=find(i+n)$ 即可。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5,P=1e9;
int n,m,k,cnt,kcnt,fa[N<<1];
long long ans;
vector<pair<int,bool>> mem[N];
int find(int p){return(p==fa[p])?(p):(fa[p]=find(fa[p]));}
inline void merge(int u,int v,bool flag){
    if(flag){
        if(find(u)==find(v)) return;
        fa[find(u)]=find(v),fa[find(u+n)]=find(v+n),--kcnt;
    }
    else{
        if(find(u)==find(v+n)) return;
        fa[find(u+n)]=find(v),fa[find(u)]=find(v+n),--kcnt;
    }
}
inline long long qp(long long a,int b,int p=P){
    long long res(1);
    for(a%=p;b;a=a*a%p,b>>=1) if(b&1) res=res*a%p;
    return res;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> m >> k,kcnt=n;
    for(int i(1);i<=2*n;++i) fa[i]=i;
    for(int i(1),x,y,c;i<=k;++i) cin >> x >> y >> c,mem[y].push_back({x,c});
    for(int i(1);i<=m;i+=2) for(int j(1);j<mem[i].size();++j) merge(mem[i][j-1].first,mem[i][j].first,mem[i][j].second==mem[i][j-1].second);
    for(int i(2);i<=m;i+=2) for(int j(1);j<mem[i].size();++j) merge(mem[i][j-1].first,mem[i][j].first,(mem[i][j].second!=mem[i][j-1].second)^(mem[i][j-1].first-mem[i][j].first&1)^1);
    for(int i(1);i<=n;++i) if(find(i)==find(i+n)) return cout << 0,0;
    for(int i(1);i<=m;++i) cnt+=(mem[i].empty());
    cout << qp(2,cnt)*qp(2,kcnt-1)%P;
    return 0;
}
```
