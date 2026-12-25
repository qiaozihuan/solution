好题啊，给我【中间忘了】的感觉。

# 题意

给两棵树 $A,B$。然后对于 $A$ 里的所有边 $(u,v)$，找一个 $B$ 里的边 $(x,y)$，使得 $A$ 删去 $(u,v)$ 加上 $(x,y)$ 后仍是棵树，$B$ 删去 $(x,y)$ 加上 $(u,v)$ 后也仍是棵树。  
可以证明有解。如有多解任一即可。

# 做法

考虑枚举 $A$ 里的边，然后找 $B$ 里面那些边可以用过来。   
不妨认为 $u$ 是 $v$ 的父亲。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/pl40gxdv.webp)

发现一定是形如这样的边，左边是 $A$，右边是 $B$。（图画成无根树了对不起）  
于是，我们要求 $(x,y)$ 必须一个在 $v$ 子树内，一个在 $v$ 子树外。

然后，我们还得让 $u,v$ 在 $(x,y)$ 两边。类似的刻画比较困难。我们发现，加上 $(u,v)$ 这条边后，$B$ 树出现了一个环，因此 $(x,y)$ 一定在这个环上！发现这个时候我们已经刻画完了这个条件。

把这个边去掉，环就变成了 $B$ 树上 $u$ 到 $v$ 的路径，所以就是要在 $u\sim v$ 的路径上，找一条边，使得一个在 $v$ 子树内，一个在 $v$ 子树外。

~~这个时候，你打暴力可以在隔壁 OJ 直接通过但在这题就是一整个过不去。~~

我们考虑怎么快速的求这个东西。发现这难以用数据结构什么的直接维护。  
于是你考虑二分，如果已知当前路径内存在一个合法的边，你需要判左边有还是右边有。  
你发现这个和零点存在定理有一点像，于是你考虑套用。

具体的，我们先证明，对于一个以一个 $v$ 子树外节点开头，一个 $v$ 子树内节点结尾的路径中，必存在一个边，两端一个内一个外。  
考虑反证，假设一个也没有，于是开头的下一个一定是 $v$ 外的，然后可以这样一直递推下去直到推没。证完了。  
我们顺便证明了一下题面中所说的：  

>可以证明，在给定约束下，对于每个 $i$，都至少存在一个满足要求的整数 $j$。

因为我们判的路径，一端为 $u$ 在 $v$ 子树外，一端为 $v$ 在 $v$ 子树内，必然存在一个合法的边。

于是我们就可以随便做了，我们考虑对于中点，然后看下他是 $v$ 内还是 $v$ 外。接着找到和他异色的一端即可递归。  
于是做完了，如果 $O(\log n)$ 求中点，时间复杂度是 $O(n\log^2 n)$ 的。

~~然后这个算法在隔壁 OJ 被暴力打爆了。~~

# 实现

```cpp
#include<bits/stdc++.h>
#define vec vector<int>
#define pii pair<int,int>
#define mod 1000000007
#define inf 1145141919810000
using namespace std;

int lowbit(int x){return x&(-x);}
int max(int a,int b){return a>b?a:b;}
int min(int a,int b){return a<b?a:b;}

int n,t1,t2,t3;

vector<pii> aes,aedges[200005],bedges[200005];
int bz[19][200005],dfn[200005],dft,siz[200005],dep[200005],fae[200005]; 

void dfs1(int x,int fa){
	dfn[x]=++dft;
	siz[x]=1;
	for(auto v:aedges[x]){
		if(v.first==fa)continue;
		dfs1(v.first,x);
		siz[x]+=siz[v.first];
	}
}
void dfs2(int x,int fa){
	bz[0][x]=fa;
	dep[x]=dep[fa]+1;
	for(auto v:bedges[x]){
		if(v.first==fa)continue;
		fae[v.first]=v.second;
		dfs2(v.first,x);
	}
}
int lca(int a,int b){
	if(dep[a]<dep[b])swap(a,b);
	for(int i=18;i>=0;i--){
		if(dep[bz[i][a]]>=dep[b]){
			a=bz[i][a];
		}
	}
	if(a==b)return a;
	for(int i=18;i>=0;i--){
		if(bz[i][a]!=bz[i][b]){
			a=bz[i][a];
			b=bz[i][b];
		}
	}
	return bz[0][a]; 
}
int midnode(int a,int b){
	int c=lca(a,b),dis=dep[a]+dep[b]-2*dep[c],awa=dis/2,ans;
	if(dep[a]-dep[c]>=awa){
		ans=a;
		for(int i=18;i>=0;i--){
			if((awa>>i)&1){
				ans=bz[i][ans];
			}
		}
	}else{
		ans=b;
		for(int i=18;i>=0;i--){
			if((awa>>i)&1){
				ans=bz[i][ans];
			}
		}
	}
	return ans;
}
int midnode(int a,int b,int dis){
	int awa=dis/2,ans;
	if(dep[a]>=dep[b]){
		ans=a;
		for(int i=18;i>=0;i--){
			if((awa>>i)&1){
				ans=bz[i][ans];
			}
		}
	}else{
		ans=b;
		for(int i=18;i>=0;i--){
			if((awa>>i)&1){
				ans=bz[i][ans];
			}
		}
	}
	return ans;
}
int finqj(int u,int v,int l,int r,int dis=0){
	if(bz[0][u]==v)return u;
	if(bz[0][v]==u)return v;
    if(!dis)dis=dep[u]+dep[v]-2*dep[lca(u,v)];
	int t1=midnode(u,v,dis),t2=dis/2;
	if(dfn[t1]>=l && dfn[t1]<=r){
        if(dep[u]>=dep[v])t2=dis/2;
        else t2=dis-dis/2;
		return finqj(u,t1,l,r,t2);
	}else{
        if(dep[u]<=dep[v])t2=dis/2;
        else t2=dis-dis/2;
		return finqj(t1,v,l,r,t2);
	}
}
void solve(){
	cin>>n;
	for(int i=1;i<=n-1;i++){
		cin>>t1>>t2;
		aes.push_back({t1,t2});
		aedges[t1].push_back({t2,i});
		aedges[t2].push_back({t1,i});
	} 
	for(int i=1;i<=n-1;i++){
		cin>>t1>>t2;
		bedges[t1].push_back({t2,i});
		bedges[t2].push_back({t1,i});
	}
	dfs1(1,0);
	dfs2(1,0);
	for(int i=1;i<=18;i++){
		for(int j=1;j<=n;j++){
			bz[i][j]=bz[i-1][bz[i-1][j]];
		}
	}
	for(int i=0;i<n-1;i++){
		t1=aes[i].first;t2=aes[i].second;
		if(siz[t1]<siz[t2])swap(t1,t2);
		t3=finqj(t1,t2,dfn[t2],dfn[t2]+siz[t2]-1);
		cout<<fae[t3]<<'\n';
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	solve();
	return 0;
}

```

# 假如你被卡 #19

那么你需要注意常数优化。不要在求中点时计算 $lca$。
