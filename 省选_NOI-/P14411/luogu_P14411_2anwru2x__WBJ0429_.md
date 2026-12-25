好像是唯一一个 $O(n \sqrt n)$ 做法。~不过喜提最劣解~

首先不难发现这是棵树。考虑对每个点都进行建块，那么一共有 $n$ 个块。详细地，对于一个点 $u$，设它的 $\sqrt n$ 级祖先为 $grp_u$，则点 $u$ 所对应的块 $block_u$ 中就记录了 $u$，$fa_u$，$fa_{fa_u}$，$\cdots$，$grp_u$ 这些点。

显然地，我们可以用并查集来维护连通性。对于修改，我们把 $A$ 到 $B$ 的路径拆成若干段，每一段尽量整块跳。如果整块内还有未铺的边，就逐条检查块内的边，未铺则铺上，并把这次铺路的影响传播到所有覆盖该点的块（因为一个点可能被多个块包含）。若整块已满，直接跳到 $grp_u$。零散段逐条边修即可，查询同理。

由于每条边只能被铺一次，所在块满了就可以整块跳过，所以修改的均摊复杂度是 $O(\sqrt n)$，查询每次也是 $O(\sqrt n)$。总复杂度 $O(n\sqrt n)$。

需要先离线下来存树的样子哦！

::::success[Code]
```
#include<bits/stdc++.h>
#define eb emplace_back
using namespace std;
char *p1,*p2,buf[1<<22],out_buf[1<<22],*p_out=out_buf;
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
inline int read(){int x=0,f=1;char ch=nc();while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=nc();}while(ch>=48&&ch<=57){x=(x<<3)+(x<<1)+(ch^48);ch=nc();}return x*f;}
inline void write(int x){if(x<0){*p_out++='-';x=-x;}if(x>9){write(x/10);}*p_out++=x%10+'0';}
inline void putch(char c){*p_out++=c;}
inline void flush_out(){fwrite(out_buf,1,p_out-out_buf,stdout);p_out=out_buf;}
const int N=1e5+5;
const int blo=130;
int n,q,bel[N],fa[N],grp[N],h[N],deep[N],vis[N],block[N];
vector<int>rec[N];
vector<int>e[N];
struct QUE{
	int t,a,b;
}Q[N*3];
inline int find(int x){
	return (bel[x]==x)?x:bel[x]=find(bel[x]);
} 
inline void dfs(int u,int la){
	deep[u]=deep[la]+1;
	vis[u]=1;
	fa[u]=la;
	for(int v:e[u]){
		if(v==la)continue;
		dfs(v,u);
	}
} 
inline void add(int x){
	for(int i:rec[x]){
		block[i]++; 
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0); 
	n=read(),q=read();
	for(int i=1;i<=n;i++){
		bel[i]=i;
	}
	for(int i=1;i<=q;i++){
		Q[i].t=read(),Q[i].a=read(),Q[i].b=read();
		if(Q[i].t==1){
			if(find(Q[i].a)!=find(Q[i].b)){
				bel[find(Q[i].a)]=find(Q[i].b);
				e[Q[i].a].eb(Q[i].b);
				e[Q[i].b].eb(Q[i].a);
			}
		}
	}
	for(int i=1;i<=n;i++){
		bel[i]=i;
	}
	for(int i=1;i<=n;i++){
		if(!vis[i]){
			dfs(i,0);
		} 
	}
	for(int a=1;a<=n;a++){
		int www=a;
		for(int i=1;i<=blo&&www;i++){
			rec[www].eb(a);
			www=fa[www];
		}
		grp[a]=www;
	}
	for(int i=1;i<=q;i++){
		int t=Q[i].t,a=Q[i].a,b=Q[i].b;
		if(t==1){
			if(find(a)!=find(b)){
				bel[find(a)]=find(b);
			}
			else{
				int ga=a,gb=b;
				if(deep[ga]>deep[gb]){
					swap(ga,gb);
				}
				while(deep[ga]<=deep[grp[gb]]){
					if(block[gb]!=blo){
						for(int j=gb;j!=grp[gb];j=fa[j]){
							if(!h[j]){
								h[j]=1;
								add(j);
							}
						}
					}
					gb=grp[gb];
				}
				while(deep[ga]<deep[gb]){
					if(!h[gb]){
						h[gb]=1;
						add(gb);
					}
					gb=fa[gb];
				}
				while(grp[ga]!=grp[gb]){
					if(block[ga]!=blo){
						for(int j=ga;j!=grp[ga];j=fa[j]){
							if(!h[j]){
								h[j]=1;
								add(j);
							}
						}
					}
					if(block[gb]!=blo){
						for(int j=gb;j!=grp[gb];j=fa[j]){
							if(!h[j]){
								h[j]=1;
								add(j);
							}
						}
					}
					ga=grp[ga],gb=grp[gb];
				}
				while(ga!=gb){
					if(!h[ga]){
						h[ga]=1;
						add(ga);
					}
					if(!h[gb]){
						h[gb]=1;
						add(gb);
					}
					ga=fa[ga],gb=fa[gb];
				}
			}
		}
		else{
			if(find(a)!=find(b)){
				write(-1);
			} 
			else{
				int ga=a,gb=b,res=0;
				if(deep[ga]>deep[gb]){
					swap(ga,gb);
				}
				while(deep[ga]<=deep[grp[gb]]){
					res+=blo-block[gb];
					gb=grp[gb];
				}
				while(deep[ga]<deep[gb]){
					res+=1-h[gb];
					gb=fa[gb];
				}
				while(grp[ga]!=grp[gb]){
					res+=(blo<<1)-block[ga]-block[gb];
					ga=grp[ga],gb=grp[gb];
				}
				while(ga!=gb){
					res+=2-h[ga]-h[gb];
					ga=fa[ga],gb=fa[gb];
				}
				write(res);
			}
			putch('\n');
		}
	}
	flush_out();
} 
```
::::
