## 思路

发现部分分有 $S=2$ 的情况，先考虑 $S=2$ 怎么做。

当 $S=2$ 时我们要把整个集合分成两部分，且两部分相同题目的提交数量之差不超过 $1$。

转换一下题意，对于所有提交中相同的题目，我们把它们尽量均匀分成两份，随后让左边的提交和右边的提交不在相同的部分，这样最多只会剩下一道多余的提交，也就满足了两部分相同题目的提交数量之差最多为 $1$。这种方式启发我们对提交进行黑白染色，颜色表示提交所处的部分。

对于在同一个评测机的两道提交，它们显然不在一个部分，于是先将所有评测机中的两道提交连边。随后我们便像上面一样，对于不在一个评测机且相同题目的两道提交进行连边即可。

由于每个点的度数最多为 $2$，且同一评测机之间的两个提交一定有一条连边，所以这样建出来的图一定不会存在奇环，也就一定可以进行黑白染色。

举个例子，如以下样例：

```
3 2 3
1 2
2 3
1 3
```

它建图后黑白染色的结果是这样的：

![](https://cdn.luogu.com.cn/upload/image_hosting/zttkhik1.png)

因此输出即为：

```
1 2
2 3
3 1
```

由此我们便解决了 $S=2$ 的子问题。接下来考虑一般情况。

$S=2^k$ 很有特殊性，我们可以想到分治。

对于每次分治，我们考虑将一段区间分成两部分，使得这两部分的相同题目提交数量之差最多为 $1$，然后再对这两部分分别进行分治，便可以满足题目条件。具体处理方式跟 $S=2$ 的情况是一模一样的，就是把两部分拍成两列跑 $S=2$ 的算法即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int x,id,c;
};
struct node2{
	int x,y;
};
pair<node2,node2> a[500005];
int n,m,k,c[600005];
vector<int> in[500005],t[500005],tt[500005];
vector<node> pp;
void add(int x,int y){
	tt[x].push_back(y);
	tt[y].push_back(x);
}
bool cmp(node x,node y){
	return x.x==y.x?x.c>y.c:x.x<y.x;
}
void dfs(int x){
//	cout<<x<<":"<<c[x]<<endl;
	for(int v:tt[x])
		if(c[v]==-1) c[v]=!c[x],dfs(v);
}
void sol(int l,int r){
	if(l>=r) return;
	int mid=(l+r)/2;
	vector<node2> L,R;
	for(int i=1;i<=n;i++)
		for(int j=l;j<=r;j++)
			if(j<=mid) L.push_back({i,j});
			else R.push_back({i,j});
	pp.clear();
	for(int i=1;i<=2*L.size();i++)
		tt[i].clear();
	for(int x,y,i=1;i<=L.size();i++){
		a[i]={L[i-1],R[i-1]};
//		cout<<L[i-1].x<<" "<<L[i-1].y<<":"<<R[i-1].x<<" "<<R[i-1].y<<endl;
		x=t[L[i-1].x][L[i-1].y],y=t[R[i-1].x][R[i-1].y];
		if(x==y) pp.push_back({x,i*2,1});
		else pp.push_back({x,i*2-1,0}),pp.push_back({y,i*2,0});
		add(i*2-1,i*2);
	}
	sort(pp.begin(),pp.end(),cmp);
	int st=0;
	for(int i=1;i<pp.size();i++){
		while(pp[i].x!=pp[st].x||pp[st].c==-1) st++;
		if(st==i) continue;
		if(pp[st].c==1){
			if(pp[i].c==1)
				add(pp[st].id-1,pp[i].id-1),add(pp[st].id,pp[i].id),pp[st].c--,pp[i].c--;
			else
				add(pp[st].id-1,pp[i].id);
		}
		else
			add(pp[st].id,pp[i].id);
		pp[st].c--,pp[i].c--;
	}
	memset(c,-1,sizeof(c));
	for(int i=1;i<=2*L.size();i++)
		if(c[i]==-1) c[i]=0,dfs(i);
	for(int i=1;i<=L.size();i++)
		if(!c[i*2-1]) swap(t[a[i].first.x][a[i].first.y],t[a[i].second.x][a[i].second.y]);
	sol(l,mid);
	sol(mid+1,r);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)
		for(int x,j=1;j<=m;j++)
			cin>>x,t[i].push_back(x);
	sol(0,m-1);
	for(int i=1;i<=n;i++,cout<<endl)
		for(int j=0;j<m;j++)
			cout<<t[i][j]<<" ";
	return 0;
}
```
