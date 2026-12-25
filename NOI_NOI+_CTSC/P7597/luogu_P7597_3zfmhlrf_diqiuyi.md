猎奇题。理论询问次数好像爆标了？（如果我没有分析错的话）

首先可以通过询问每个点到根的距离把所有点分层。然后每个点的父亲一定在它的上一层。假设当前层有 $a$ 个点，下一层有 $b$ 个点，有一个暴力的根号分治做法：如果 $a>\sqrt{n}$ 就把 $a$ 个点的所有子树都问出来，否则用 $ab$ 次 $1$ 操作给下层寻找父亲即可。这样是 $O(n\sqrt{n})$ 次操作，可以通过弱化版。

加强版的限制要严很多，由于是询问子树，不难想到尽量只询问轻子树，这样就可以做到 $O(n\log n)$ 次询问。注意到树剖按 `siz` 加权随机复杂度也是正确的，考虑在子树内随机 $k$ 个点，然后把这 $k$ 个点所在的子树给标记（这个只要判断距离深度差是否相等）。未被标记的子树期望大小是 $\frac{siz}{k+1}$，而标记过的点可以直接暴力枚举找到它的儿子，递归处理即可。这样的话期望代价大致为 $kn+n\log_{k}n$，取 $k=\frac{\log n}{\log\log n}$ 即可做到 $O(\frac{n\log n}{\log\log n})$ 的代价，实际上取 $k=3$ 可以通过。

这份代码给询问次数加了一些常数上的优化。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int B=8,K=3;
int n,dep[5005],fa[5005];
mt19937 rnd(time(0));
int qd(int u,int v){
	cout<<"? 1 "<<u<<' '<<v<<endl;
	int res;
	cin>>res;
	return res;
}
void solve(int dp,vector<vector<int>> &vc){
	if(dp+1>=vc.size()) return ;
	if(vc[dp].size()<=B){
		for(int x:vc[dp+1]){
			for(int i=0;i+1<vc[dp].size();i++)
				if(qd(x,vc[dp][i])==1){
					fa[x]=vc[dp][i];
					break;
				}
			if(!fa[x]) fa[x]=vc[dp].back();
		}
		return solve(dp+1,vc);
	}
	vector<int> tmp;
	for(int i=dp+1;i<vc.size();i++)
		for(int x:vc[i])
			tmp.push_back(x);
	vector<bool> vis(vc[dp].size()),vis2(tmp.size());
	for(int t=0;t<K&&t<tmp.size();t++){
		int p;
		while(vis2[p=rnd()%tmp.size()]);
		vis2[p]=1,p=tmp[p];
		int fr=-1;
		for(int i=0;i+1<vc[dp].size();i++)
			if(qd(p,vc[dp][i])==dep[p]-dp){
				fr=i;
				break;
			}
		if(fr==-1) fr=vc[dp].size()-1;
		vis[fr]=1;
	}
	vector<int> vvc;
	for(int i=0;i<vc[dp].size();i++){
		if(!vis[i]){
			vector<vector<int>> v2;
			cout<<"? 2 "<<vc[dp][i]<<endl;
			int siz;
			cin>>siz;
			for(int x;siz--;){
				cin>>x;
				if(v2.size()<=dep[x]) v2.resize(dep[x]+1);
				if(x!=vc[dp][i]) v2[dep[x]].push_back(x);
				if(dep[x]==dep[vc[dp][i]]+1) fa[x]=vc[dp][i];
			}
			solve(dp+1,v2);
		}
		else vvc.push_back(vc[dp][i]);
	}
	vector<vector<int>> v2;
	for(int i=dp+1;i<vc.size();i++){
		vector<int> r;
		for(int j:vc[i])
			if(!fa[j])
				r.push_back(j);
		if(!r.size()) break;
		v2.resize(i+1),v2[i]=r;
	}
	for(int i=0;i<vvc.size();i++){
		int x=vvc[i];
		for(int j:vc[dp+1])
			if(!fa[j]&&(i+1==vvc.size()||qd(x,j)==1))
				fa[j]=x;
	}
	solve(dp+1,v2);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n;
	vector<vector<int>> vc;
	vc.resize(1),vc[0]={1};
	for(int i=2;i<=n;i++){
		dep[i]=qd(1,i);
		if(vc.size()<=dep[i]) vc.resize(dep[i]+1);
		vc[dep[i]].push_back(i);
	}
	for(int i=0;i<vc.size();i++) 
		shuffle(vc[i].begin(),vc[i].end(),rnd);
	solve(0,vc);
	cout<<"! ";
	for(int i=2;i<=n;i++) cout<<fa[i]<<' ';
	cout<<endl;
	return 0;
}
```
