[P3994 高速公路](https://www.luogu.com.cn/problem/P3994)

做法：李超线段树。

根据题意可写出状态转移方程：

$$f[y]=\max(f[y],f[x]+(dis[y]-dis[x])*p[y]+q[y])$$

其中 $x$ 是 $y$ 的祖先节点，也就是 $y$ 到根节点的简单路径上的所有点集合，$dis[i]$ 表示节点 $i$ 到根节点的距离，$dis[y]-dis[x]$ 就是 $x$ 与 $y$ 的距离。

直接求这个 dp 式子很明显会 TLE，考虑用李超线段树优化。

拆解方程：$f[y]=\max(f[y],f[x]-dis[x]*p[y]+dis[y]*p[y]+q[y])$，我们发现只有 $f[x]-dis[x]*p[y]$ 与 $x$ 有关。

考虑将其以直线形式插入线段树：$k=-dix[x],b=f[x]$，则 $f[y]=max(f[y],k*p[y]+b+dis[y]*p[y]+q[y])$，其中 $dis[y]*p[y]+q[y]$ 是当前值。

由于 $x$ 是 $y$ 的祖先节点，在 dfs 的过程中 $x$ 必定比 $y$ 先访问。所以每次插入 $x$，遍历其子节点并更新 $f[y]$ 的值即可。

需使用可持久化+动态开点。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+10,inf=INT_MAX;
struct node{
	int y,d;
};
vector<node> q[N];
ll k[N],b[N],dis[N],f[N];
int tr[32*N],idx,rt[N],ls[32*N],rs[32*N];
inline ll cal(int i,ll x){
	if(!i) return inf;
	return -dis[i]*x+f[i];
}
inline int newnode(int x){
	ls[++idx]=ls[x];
	rs[idx]=rs[x],tr[idx]=tr[x];
	return idx;
}
inline void modify(int &x,int l,int r,int k){
    x=newnode(x);
    if(!tr[x]){
        tr[x]=k;
        return;
    }
    int mid=(l+r)>>1;
    ll L1=cal(tr[x],l),R1=cal(tr[x],r);
    ll L2=cal(k,l),R2=cal(k,r);
    if(L1>L2&&R1>R2){
        tr[x]=k;
        return;
    }
    if(L1<=L2&&R1<=R2) return;
    if(-dis[tr[x]]<-dis[k]){
        if(cal(tr[x],mid)<cal(k,mid)) modify(rs[x],mid+1,r,tr[x]);
		else modify(ls[x],l,mid,k),tr[x]=k;
    }
	else{
        if(cal(tr[x],mid)<cal(k,mid)) modify(rs[x],mid+1,r,k);
        else modify(ls[x],l,mid,tr[x]),tr[x]=k;
    }
}
inline ll query(int x,int l,int r,ll k){
	ll res=cal(tr[x],k);
	if(l==r) return res;
	int mid=(l+r)>>1;
	if(k<=mid) res=min(res,query(ls[x],l,mid,k));
	else res=min(res,query(rs[x],mid+1,r,k));
	return res;
}
void dfs(int x){
    modify(rt[x],0,inf,x);
    int now=idx;
    for(int i=0;i<q[x].size();i++){
        int y=q[x][i].y,d=q[x][i].d;
        dis[y]=dis[x]+d;
        //query: f[x]-dis[x]*k[y]
        f[y]=query(rt[x],0,inf,k[y])+k[y]*dis[y]+b[y];
		rt[y]=rt[x];
        dfs(y);
    }
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int n,x,d;
	cin>>n;
	for(int i=2;i<=n;i++){
		cin>>x>>d>>k[i]>>b[i];
		q[x].push_back({i,d});
	}
	dfs(1);
	for(int i=2;i<=n;i++) cout<<f[i]<<'\n';
	return 0;
}
```
