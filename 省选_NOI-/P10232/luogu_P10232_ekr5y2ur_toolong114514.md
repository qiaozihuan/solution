## 解题思路
不妨先钦定机器人经过的所有转弯点均有效，首尾的可能无效点对答案的影响是显然的（$-1$ 或 $-2$）。

从网格上的 $(a,b)$ 走到 $(c,d)$ 只有以下两类方案：

- 直接沿着一个方向走过去
- 从某个方向出发，到达一个转弯点，再经过若干个转弯点到达。

考虑在转弯点之间建图。

只有转弯点的编号无法描述方向的限制，需要将每个点 $i$ 拆分成 $(i,0/1/2/3)$ 的形式，表示机器人**在到达转弯点 $i$ 并转弯之后**，方向为上/左/下/右。

我们称两个转弯点可以直达，当且仅当二者之间无需转弯（即不经过其他直达点）即可到达。

对于一个转弯点 $i$，分别考虑上下左右的直达点，按对应的方向连一条边长为 $1$ 的有向边即可。

一个转弯点 $i$ 的直达点，即为其所在行/列的前驱/后继。

若前驱/后继不存在，由到达边界可以翻折，方向不变的性质，可以定义为最后/前的点。

因为每个点只有唯一的入度和出度，最终的图一定形如若干个简单环。

只有同环内的转弯点可以互相通达。

对于一组询问 $(a,b,c,d)$ 的第二种方案，只需找到起/终点上下左右的转弯点与对应方向，分别枚举对应点，可到达的求距离（环上距离要考虑先后）最小值，若全不可达或无对应点，就是无解。

起/终点是否是转弯点会对答案产生 $+1$、$-1$ 或 $0$ 的贡献。

第一种方案若存在，答案显然为 0。

时间复杂度 $O(q+n\log{n})$ 可以通过本题。

具体操作较为繁琐，不再展开，详见代码。
## 参考代码
```cpp line-numbers
#include<algorithm>
#include<iostream>
#include<cstring>
#include<vector>
#include<map>
using namespace std;
const int INF=0x7fffffff;
const int N=1e5+10;
int tabs(int x){return (x<0)?(-x):x;}
int n,m,k,q;
struct node{
	int to,nxt;
}edge[N<<2];
int head[N<<2];
int cnt;
void add(int u,int v){
	edge[++cnt]={v,head[u]};
	head[u]=cnt;
}
bool vst[N<<2];
int dis[N<<2],blo[N<<2],len[N<<2];
int rng_cnt;
void dfs(int x){
	vst[x]=true;
	blo[x]=rng_cnt;
	len[rng_cnt]=dis[x];
	for(int i=head[x];i!=-1;i=edge[i].nxt){
		if(vst[edge[i].to]) continue;
		dis[edge[i].to]=dis[x]+1;
		dfs(edge[i].to);
	}
}
struct xld{
	int id,val;
};
bool cmp(xld pre,xld nxt){
	return pre.val<nxt.val;
}
vector<xld> r[N],c[N];//行 列 
int r_get_pre(int x,int y){
	if(!r[y].size()) return -1;
	int L=1,R=r[y].size(),res=r[y][r[y].size()-1].id;
	while(L<=R){
		int mid=(L+R)/2;
		if(r[y][mid-1].val<x){
			res=r[y][mid-1].id;
			L=mid+1;
		}else R=mid-1;
	}
	return res;
}
int r_get_nxt(int x,int y){
	if(!r[y].size()) return -1;
	int L=1,R=r[y].size(),res=r[y][0].id;
	while(L<=R){
		int mid=(L+R)/2;
		if(r[y][mid-1].val>x){
			res=r[y][mid-1].id;
			R=mid-1;
		}else L=mid+1;
	}
	return res;	
}
int c_get_pre(int x,int y){
	if(!c[x].size()) return -1;
	int L=1,R=c[x].size(),res=c[x][c[x].size()-1].id;
	while(L<=R){
		int mid=(L+R)/2;
		if(c[x][mid-1].val<y){
			res=c[x][mid-1].id;
			L=mid+1;
		}else R=mid-1;
	}
	return res;	
}
int c_get_nxt(int x,int y){
	if(!c[x].size()) return -1;
	int L=1,R=c[x].size(),res=c[x][0].id;
	while(L<=R){
		int mid=(L+R)/2;
		if(c[x][mid-1].val>y){
			res=c[x][mid-1].id;
			R=mid-1;
		}else L=mid+1;
	}	
	return res;
}
struct ccf{
	int x,y,op;
}dot[N];
map<int,map<int,int>> mp;
vector<int> p1,p2;
signed main(){
	memset(head,-1,sizeof(head));
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=k;i++){
		char ch;
		cin>>dot[i].x>>dot[i].y>>ch;
		mp[dot[i].x][dot[i].y]=i;
		if(ch=='L') dot[i].op=1;
		else dot[i].op=-1;
		r[dot[i].y].push_back({i,dot[i].x});
		c[dot[i].x].push_back({i,dot[i].y});
	}	
	for(int i=1;i<=m;i++) if(r[i].size()) sort(r[i].begin(),r[i].end(),cmp);
	for(int i=1;i<=n;i++) if(c[i].size()) sort(c[i].begin(),c[i].end(),cmp);
	for(int i=1;i<=k;i++){
		int r_pre=r_get_pre(dot[i].x,dot[i].y),r_nxt=r_get_nxt(dot[i].x,dot[i].y),c_pre=c_get_pre(dot[i].x,dot[i].y),c_nxt=c_get_nxt(dot[i].x,dot[i].y);
		if(dot[r_pre].op==1) add(i,k+r_pre);
		else add(i,3*k+r_pre); 	
		if(dot[r_nxt].op==1) add(2*k+i,3*k+r_nxt);
		else add(2*k+i,k+r_nxt); 
		if(dot[c_pre].op==1) add(k+i,2*k+c_pre);
		else add(k+i,c_pre);		
		if(dot[c_nxt].op==1) add(3*k+i,c_nxt);
		else add(3*k+i,2*k+c_nxt);
	}
	for(int i=1;i<=(k<<2);i++){
		if(!vst[i]){
			rng_cnt++;			
			dfs(i);
			len[rng_cnt]++;
		}
	}
	cin>>q;
	while(q--){
		int x1_,x2_,y1_,y2_;
		cin>>x1_>>y1_>>x2_>>y2_;
		p1.clear(),p2.clear();
		int tmp;
		if(!mp[x1_][y1_]){
			tmp=r_get_pre(x1_,y1_);
			if(tmp!=-1){
				if(dot[tmp].op==1) p1.push_back(k+tmp);
				else p1.push_back(3*k+tmp);
			}
			tmp=r_get_nxt(x1_,y1_);
			if(tmp!=-1){
				if(dot[tmp].op==1) p1.push_back(3*k+tmp);
				else p1.push_back(k+tmp);
			}
			tmp=c_get_pre(x1_,y1_);
			if(tmp!=-1){
				if(dot[tmp].op==1) p1.push_back(2*k+tmp);
				else p1.push_back(tmp);	
			} 
			tmp=c_get_nxt(x1_,y1_);
			if(tmp!=-1){
				if(dot[tmp].op==1) p1.push_back(tmp);
				else p1.push_back(2*k+tmp);
			}
		}else{
			for(int i=0;i<4;i++){
				p1.push_back(i*k+mp[x1_][y1_]);
			}
		}
		if(!mp[x2_][y2_]){
			tmp=r_get_pre(x2_,y2_);
			if(tmp!=-1) p2.push_back(2*k+tmp);
			tmp=r_get_nxt(x2_,y2_);
			if(tmp!=-1) p2.push_back(tmp);
			tmp=c_get_pre(x2_,y2_);
			if(tmp!=-1) p2.push_back(3*k+tmp);
			tmp=c_get_nxt(x2_,y2_);
			if(tmp!=-1) p2.push_back(k+tmp);
		}else{
			for(int i=0;i<4;i++){
				p2.push_back(i*k+mp[x2_][y2_]);
			}
		}
		if(!mp[x1_][y1_]&&!mp[x2_][y2_]&&((x1_==x2_&&c_get_pre(x1_,y1_)==c_get_pre(x2_,y2_))||(y1_==y2_&&r_get_pre(x1_,y1_)==r_get_pre(x2_,y2_)))){
			cout<<"0\n";
			continue;
		}
		int ans=INF;
		for(int i=0;i<p1.size();i++){
			for(int j=0;j<p2.size();j++){
				if(blo[p1[i]]!=blo[p2[j]]) continue;
				ans=min(ans,((dis[p1[i]]<=dis[p2[j]])?(dis[p2[j]]-dis[p1[i]]):(len[blo[p1[i]]]-dis[p1[i]]+dis[p2[j]])));
			}
		}
		if(ans!=INF){
			if(mp[x1_][y1_]&&mp[x2_][y2_]) ans--;
			if(!mp[x1_][y1_]&&!mp[x2_][y2_]) ans++;
			cout<<ans<<'\n';
		}else cout<<"-1\n";
	}	

	return 0;
}
/*
0上1左2下3右
*/ 
```

[AC record](https://www.luogu.com.cn/record/234979109)

Written by [toolong114514](/user/477821) on 2025/9/11.
