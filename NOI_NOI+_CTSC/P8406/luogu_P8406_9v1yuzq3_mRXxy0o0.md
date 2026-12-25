# 分析

考虑直接暴力建 PAM，维护总点数。参考启发式合并，我们希望每次暴力把较小的合并到较大的上去，这样就有两种情况。

设 $x=a_i,y=b_i$，即合并 $x$ 和 $y$。

## $cnt_x>cnt_y$

直接暴力加入 PAM 即可。

## $cnt_x\le cnt_y$

由于一个串的 PAM 与该串反转后的 PAM 除 `last` 之外全部相同，那么同时维护左右两个的 `last` 和一个 PAM 就好。这里需要一个支持前后插入，前后遍历的数据结构，这里用了两个 `vector` 维护。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+10;
int n,f[N],a[N];
int go[N*20][2],lnw[N],rnw[N],tot,len[N*20],fa[N*20],cnt[N];
inline int gf(int x){
	return f[x]==x?x:f[x]=gf(f[x]);
}
vector<int>G[N],G1[N];
inline int b(int x,int i){
	return i<1||i>G[x].size()+G1[x].size()?-1:(i<=G1[x].size()?G1[x][G1[x].size()-i]:G[x][i-G1[x].size()-1]);
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;++i){
		scanf("%1d",&a[i]);
		f[i]=i,G[i].push_back(a[i]);
		fa[tot+1]=tot+2,fa[tot+2]=tot+1,len[tot+2]=-1,lnw[i]=rnw[i]=tot+1;
		tot+=2;
	}
	for(int i=1;i<=n;++i){
		len[++tot]=1;
		fa[tot]=2*i-1;
		go[2*i][a[i]]=lnw[i]=rnw[i]=tot;
		++cnt[i];
	}
	for(int i=1,x,y;i<n;++i){
		scanf("%d%d",&x,&y);
		x=gf(x),y=gf(y);
		if(G[x].size()+G1[x].size()>G[y].size()+G1[y].size()){
			int j=G[x].size()+G1[x].size()+1;
			for(int k=G1[y].size()-1,c;~k;--k){
				c=G1[y][k];
				G[x].push_back(c);
				int p=rnw[x];
				for(;b(x,j-len[p]-1)!=c;p=fa[p]);
				if(!go[p][c]){
					len[++tot]=len[p]+2;
					int q=fa[p];
					for(;b(x,j-len[q]-1)!=c;q=fa[q]);
					fa[tot]=go[q][c]?go[q][c]:2*x-1;
					go[p][c]=tot;
					++cnt[x];
					if(len[tot]==j) lnw[x]=tot;
				}
				rnw[x]=go[p][c];
				++j;
			}
			for(int c:G[y]){
				G[x].push_back(c);
				int p=rnw[x];
				for(;b(x,j-len[p]-1)!=c;p=fa[p]);
				if(!go[p][c]){
					len[++tot]=len[p]+2;
					int q=fa[p];
					for(;b(x,j-len[q]-1)!=c;q=fa[q]);
					fa[tot]=go[q][c]?go[q][c]:2*x-1;
					go[p][c]=tot;
					++cnt[x];
					if(len[tot]==j) lnw[x]=tot;
				}
				rnw[x]=go[p][c];
				++j;
			}
			f[y]=x;
			printf("%d\n",cnt[x]);
		}
		else{
			for(int k=G[x].size()-1,c;~k;--k){
				c=G[x][k];
				G1[y].push_back(c);
				int p=lnw[y];
				for(;b(y,1+len[p]+1)!=c;p=fa[p]);
				if(!go[p][c]){
					len[++tot]=len[p]+2;
					int q=fa[p];
					for(;b(y,1+len[q]+1)!=c;q=fa[q]);
					fa[tot]=go[q][c]?go[q][c]:2*y-1;
					go[p][c]=tot;
					++cnt[y];
					if(len[tot]==G[y].size()+G1[y].size()) rnw[y]=tot;
				}
				lnw[y]=go[p][c];
			}
			for(int c:G1[x]){
				G1[y].push_back(c);
				int p=lnw[y];
				for(;b(y,1+len[p]+1)!=c;p=fa[p]);
				if(!go[p][c]){
					len[++tot]=len[p]+2;
					int q=fa[p];
					for(;b(y,1+len[q]+1)!=c;q=fa[q]);
					fa[tot]=go[q][c]?go[q][c]:2*y-1;
					go[p][c]=tot;
					++cnt[y];
					if(len[tot]==G[y].size()+G1[y].size()) rnw[y]=tot;
				}
				lnw[y]=go[p][c];
			}
			f[x]=y;
			printf("%d\n",cnt[y]);
		}
	}
	return 0;
}
```
