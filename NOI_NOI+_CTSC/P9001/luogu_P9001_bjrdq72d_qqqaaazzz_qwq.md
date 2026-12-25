快 noip 了，写题解 +rp

---

这个题迎面而来的就是图论建模的感觉，夹杂着纯贪心和特判纯环的风味。

所以来理性分析。

先考虑 **每个车位要么是空的要么是满的** 这个性质。

把已经匹配好的去掉，然后 $a_i \to b_i$ 连边。这个图一定是每个点度数恰好为 $2$，也就是这个样子：

![](https://cdn.luogu.com.cn/upload/image_hosting/5dmr4yv2.webp)

（不止一个连通块）

另外还需要培养一个观点，就是空的车位非常重要，是兵家必争之地，所以我们要让空的车位尽量多。

考虑操作长成什么样子。分成 $3$ 类点：

* 第一类点，出度为 $0$，即两个车都在离出口更近的位置。在上面属于红色的点。这种车如果想要复原，必须要一个空车位，并且从此永远占掉一个空车位。是坏点。
* 第二类点，出度为 $1$。这种点不需要特殊考虑。
* 第三类点，出度为 $2$。紫色的点。如果复原（即删除）这种点，可以赚回来一个空车位。是好点。

为了节约用“空车位”，我们在上图这么删点：

* 先删掉两个红点，然后删掉中间那个紫色的点。
* 然后变成了一条 **紫-红-...-红-紫** 的链，删掉边缘的一个红点，然后再删除边缘的一个紫色点。
* 这样很优，因为只需要 $2$ 个额外的空车位（特别考虑环长为 $2$ 的时候，只需要 $1$ 个额外的空车位）就可以完成任务。
* 还有一种情况，环上没有颜色点。这种情况需要 $1$ 次额外操作，把环上一个点挪出去，再挪回来。

于是特殊性质被我们解决。

没有特殊性质的话，我们先进行“松弛”操作，能够无损耗删除的操作直接先做了。

然后我们发现，居然和特殊性质做法一模一样了。唯一的区别是，连通块可以不是环，而是链。

这个时候我们应该倾向于先删除链，因为  **紫-红-...-红-紫** 的链能够赚出来一个空车位，可能未来就会用到。

这组样例涵盖了所有情况，文字写的有点抽象可以看这个理解：

```
input :
10 12
1 2
2 3
3 1

4 0
4 5
6 5
6 0

7 10
7 9
8 9
8 10
0 0

answer :
14
5 12
6 12
7 6
5 4
9 5
10 5
8 7
11 7
11 10
9 8
2 9
1 2
3 1
9 3
```

故最终复杂度 $\Theta(n \log n)$，维护空车位的位置用了 `set`。

代码如下：

```cpp
#include <bits/stdc++.h>
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
using namespace std;
/*
by qqqaaazzz
*/
int n,m;
int a[500010],b[500010];
pair<int,int>E[500010];
void play(int x,int y){
	if(E[x].first==0)E[x].first=y;
	else E[x].second=y;
}vector<pair<int,int> >all;
int cnt=0;
set<int>able;

void print(int x,int y,int z){
	all.push_back({x,y});
	if(a[y]==0)able.erase(y);
	
	int g6;
	if(b[x])g6=b[x],b[x]=0;
	else g6=a[x],a[x]=0;
	if(a[y]==0)a[y]=g6;
	else b[y]=g6;
	
	if(a[x]==0)able.insert(x);
}
int G(int x){
	if(b[x])return b[x];
	return a[x];
}
vector<int>v[500010];
bool col[500010];
bool can[1024][1024];
int val[500010];
bool vis[500010];
int in[500010];
int st[500010];
int been[500010];

void solve(int col){
	if(been[col])return;
	been[col]=1;
	
	if(val[col]==2){
		if(able.empty()){
			cout<<-1;exit(0);
		}
		int id=*(able.begin());
		print(E[col].first,id,0);
		print(E[col].second,id,0);
	}
	else{
		int i=E[col].first,j=E[col].second;
		if(i!=j&&G(i)==col&&G(j)==col&&b[i]==0){
			print(j,i,0);return;
		}
		swap(i,j);
		if(i!=j&&G(i)==col&&G(j)==col&&b[i]==0){
			print(j,i,0);return;
		}
	}
}
bool qq[500010];
void need(int x){
	for(auto j : v[x])need(j);
	solve(x);
}
bool C[500010];
vector<int>G2[500010];
vector<int>A,B;

void dfs(int d,int fa,int root){
	if(C[d])return;
	C[d]=1;
	A.push_back(d);
	for(auto i : G2[d]){
		dfs(i,d,root);
	}
}

void solve637(){
	for(int i=1;i<=m;i++){
		if(a[i]==b[i]){
			qq[a[i]]=1;
			continue;
		}
		if(n==m){
			cout<<-1;exit(0);
		}
		val[a[i]]+=2;
		val[b[i]]+=1;
		if(b[i]&&a[i]){
			v[a[i]].push_back(b[i]),++in[b[i]];
			G2[a[i]].push_back(b[i]),G2[b[i]].push_back(a[i]); 
		}
	}
	vector<pair<int,vector<int> > >tun;
	int may=0;
	for(int j=1;j<=m;j++)if(a[j]==0&&b[j]==0)++may;
	
	for(int i=1;i<=n;i++){
		A.clear();
		dfs(i,0,i);
		int S2=0;
		
		int better=i;
		for(int i=0;i<A.size();i++){
			S2+=(val[A[i]]==4?1:(val[A[i]]==2?-1:0));
			if(in[A[i]]==0)better=A[i];
			C[A[i]]=0;
		}
		A.clear();
		dfs(better,0,better);
		tun.push_back({S2,A});
		may+=S2;
	}
	sort(tun.begin(),tun.end());reverse(tun.begin(),tun.end());
	for(auto i : tun)for(auto j : i.second)if(val[j]==4)need(j);
	
	//环反而还好说。
	int any=0;
	for(int i=1;i<=n;i++)if(b[i]==0)any=i;
	for(int i=1;i<=n;i++){
		if(been[i]==0&&qq[i]==0){
			int cur=i;
			vector<int>all;
			while(1){
				been[cur]=1;
				all.push_back((b[E[cur].first]==cur?E[cur].first:E[cur].second));
				cur=v[cur][0];
				if(cur==i)break;
			}
			print(all.back(),any,0);
			for(int i=all.size()-2;i>=0;i--){
				print(all[i],all[i+1],0);
			}
			print(any,all[0],0);
		}
	}
}

signed main()
{
	FAST;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>a[i]>>b[i];
		if(a[i])play(a[i],i);
		if(b[i])play(b[i],i);
		if(a[i]==0)able.insert(i);
	}
	queue<int>q;
	for(int i=1;i<=m;i++){
		if(a[i]&&b[i]==0){
			q.push(i);
		}
	}
	while(!q.empty()){
		int f=q.front();
		q.pop();
		if(a[f]==0)continue;//旧记录了。
		 
		int ano=(E[a[f]].first==f?E[a[f]].second:E[a[f]].first);
		if(b[ano]==a[f]){
			print(ano,f,0);
			q.push(ano);
		}
		else if(b[ano]==0&&a[ano]==a[f]){
			print(ano,f,0);
		}
	}
	solve637();
	cout<<all.size()<<"\n";
	for(auto i : all)cout<<i.first<<" "<<i.second<<"\n";
	return 0;
}
```
