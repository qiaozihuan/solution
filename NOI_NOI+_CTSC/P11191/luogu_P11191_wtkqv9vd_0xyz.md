这一题我扫了一眼官方题解，看到 $lst$ 就想出正解了。从左到右扫描，扫到 $i$ 时令 $r=i$，定义 $lst_t$ 为可以使得 $t$ 点剧团演出的最大 $l$。对于 $lst$ 数组的修改，发现当 $i$ 增大时，只有一个点有改变：$lst_{a_i}\leftarrow\max(lst_{a_i},h_{a_i}=\max\limits_{(a_i,j)\in E}\{lst_j\})$。如果暴力枚举 $a_i$ 的出边，是 $O(km)$ 的，可能超时。所以我们分类讨论：
- 如果 $a_i$ 的出边不超过 $B$ 条，则暴力枚举其出边，时间复杂度 $O(kB)$。
- 如果 $a_i$ 的出边超过 $B$ 条，这样的点只有最多 $\frac{m}{B}$ 个，从而我们对于所有点都把它的前驱中所有出边超过 $B$ 条的点的编号记录在 $p$ 中，当 $lst_x$ 更新的时候，就顺便更新一下 $p_x$ 中节点的 $h$，时间复杂度 $O(\frac{m}{B})$。

取 $B=\sqrt m$，就得到了一个时空复杂度均 $O(k\sqrt m)$ 的方法，且常数极小。

在实时更新 $lst$ 之后，我们对于 $r=i$ 的询问 $l$，实际上就是对于 $1\le j\le n$，要求出有多少 $lst_j\ge l$。在 $lst$ 的值域上开一个树状数组，维护单点加减，查询前缀和就行了。

总时间复杂度 $O(k\sqrt m+(k+q)\log k)$。空间复杂度 $O(k\sqrt m)$。代码好短啊。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int _=4e5+5;
int B,C,n,m,k,q,a[_],c[_],d[_],h[_],l[_],s[_],v[_];
vector<int>e[_],f[_],p[_];
vector<pair<int,int> >b[_];
void add(int x,int v){
	for(x++;x<=k;x+=x&-x)c[x]+=v;
}
int sum(int x){
	int o=0;
	for(x++;x;x-=x&-x)o+=c[x];
	return o;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>C>>n>>m>>k>>q;B=sqrt(m);
	for(int i=1,x,y;i<=m;i++)cin>>x>>y,d[x]++,e[x].push_back(y),f[y].push_back(x);
	for(int i=1;i<=n;i++)
		for(auto j:f[i])
			if(d[j]>B)p[i].push_back(j);
	for(auto i:f[1])v[i]=1;
	for(int i=1;i<=k;i++)cin>>a[i];
	for(int i=1,x,y;i<=q;i++)cin>>x>>y,b[y].push_back({x,i});
	for(int i=1;i<=k;i++){
		add(l[a[i]],-1);
		if(d[a[i]]<=B)for(auto j:e[a[i]])h[a[i]]=max(h[a[i]],l[j]);
		if(v[a[i]])l[a[i]]=i;
		add(l[a[i]]=max(l[a[i]],h[a[i]]),1);
		for(auto j:p[a[i]])h[j]=max(h[j],l[a[i]]);
		for(auto j:b[i])s[j.second]=n-1+sum(j.first-1);
	}
	for(int i=1;i<=q;i++)cout<<s[i]<<'\n';
	return 0;
}
```
