场上 1h 秒的 $O(\frac{n^2}\omega+qn^\frac 23)$ 做法，大样例跑了 4.8s，应该能过，希望不是因为石实的机子太块导致的。顺便分享一下我的思路。

第一反应：DAG 链剖分？但是不会怎么办。想了很久怎么把图上后继拆成若干个区间，但是一直不会。又想了想图是树怎么做，大概可以启发式合并，但是很没有前途。

然后发现连不带修都不会！于是想不带修。既然从图上入手非常困难，那么干脆转换思路，从 $a_y$ 入手。注意到 $n\le 10^5$，考虑对 $a$ 分块。

整块考虑 $O(\frac{n^2}B)$ 预处理出 $f_{u,i}$ 表示 $u$ 能到达的点中，$a_y$ 属于第 $i$ 块的 $y$ 中的 $\max b_y$。对于散块，$O(\frac{n^2}\omega)$ 预处理每个点能到达的点，然后只用枚举每个 $a_y$ 对应的 $y$ 是否可以从 $x$ 到达并更新最大值。$O(qB)$。

然后再顺着考虑带修怎么做。如果直接修改每个 $a_x,b_x$ 能影响到的点，复杂度显然不能接受。怎么办？直接上操作分块！套路地，每 $S$ 次操作重新预处理 $f$，查询时只用枚举块内的 $S$ 个 $a,b$ 有变化的点现在的位置，判断是否可达。这样复杂度是 $O(\frac{n^2}\omega+\frac{qn^2}{BS}+qB+\frac{qn}B+qS)$。注意到此时取 $B=S=n^{\frac 23}$ 复杂度即为 $O(\frac{n^2}\omega+qn^{\frac 23})$。

如果说卡常的话，我块长直接取的 $3100\approx n^\frac 23$，尝试过调块长但是效果不好。一些可能的常数优化是，对一个操作块内有变化的数进行去重。不过上述操作常数都相当小，理论上应该是可过的吧？

代码待补。很小清新，2kb 多。

upd：复现了一下，和考场代码应该基本没区别。在洛谷原来用了个 vector 存有修改的点，最慢点 7.97s，改成数组之后最慢点只有 7.18s。还好场上改成了后者。

块长改成 $2500$ 后跑进了 7s。最优块长大概是这附近？

code：

```cpp
const int B=3100;
int n,m,q,k,a[N],b[N],pa[N],f[N][107],c[N<<1];
int id[N],bl[N],br[N];
bool vis[N];
bitset<N> ins[N];
int tot,head[N];
struct node{
	int to,nxt;
}e[N<<1];
struct Node{
	int op,x,y,u;
}d[N];
il void add(int u,int v){
	e[++tot]={v,head[u]},head[u]=tot;
}
void Yorushika(){
	read(n,m,q),tot=0;
	rep(i,1,n){
		head[i]=0;
	}
	rep(i,1,m){
		int u,v;read(u,v);
		add(u,v);
	}
	drep(u,n,1){
		ins[u].reset();
		go(i,u){
			int v=e[i].to;
			ins[u]=ins[u]|ins[v];
		}
		ins[u][u]=1;
	}
	rep(i,1,n){
		read(a[i]),pa[a[i]]=i;
	}
	rep(i,1,n){
		read(b[i]);
	}
	rep(i,1,n){
		id[i]=(i-1)/B+1;
	}
	rep(i,1,id[n]){
		bl[i]=(i-1)*B+1,br[i]=min(i*B,n);
	}
	rep(i,1,q){
		read(d[i].op);
		if(d[i].op<=2){
			read(d[i].x,d[i].y);
		}else{
			read(d[i].u,d[i].x,d[i].y);
		}
	}
	rep(j,1,(q-1)/B+1){
		int L=(j-1)*B+1,R=min(j*B,q);
		k=0;
		rep(i,L,R){
			if(d[i].op<=2){
				c[++k]=d[i].x,c[++k]=d[i].y;
			}
		}
		sort(c+1,c+k+1),k=unique(c+1,c+k+1)-c-1;
		rep(i,1,k){
			vis[c[i]]=1;
		}
		drep(u,n,1){
			mems(f[u],0);
			go(i,u){
				int v=e[i].to;
				rep(k,1,id[n]){
					f[u][k]=max(f[u][k],f[v][k]);
				}
			}
			if(!vis[u]){
				f[u][id[a[u]]]=max(f[u][id[a[u]]],b[u]);
			}
		}
		rep(i,L,R){
			if(d[i].op==3){
				int u=d[i].u,l=d[i].x,r=d[i].y,x=id[l],y=id[r],ans=0;
				if(x==y){
					rep(i,l,r){
						if(ins[u][pa[i]]){
							ans=max(ans,b[pa[i]]);
						}
					}
				}else{
					rep(i,l,br[x]){
						if(ins[u][pa[i]]){
							ans=max(ans,b[pa[i]]);
						}
					}
					rep(i,bl[y],r){
						if(ins[u][pa[i]]){
							ans=max(ans,b[pa[i]]);
						}
					}
					rep(i,x+1,y-1){
						ans=max(ans,f[u][i]);
					}
				}
				rep(i,1,k){
					int v=c[i];
					if(a[v]>=l&&a[v]<=r&&ins[u][v]){
						ans=max(ans,b[v]);
					}
				}
				printf("%d\n",ans);
			}else if(d[i].op==1){
				int x=d[i].x,y=d[i].y;
				swap(a[x],a[y]),swap(pa[a[x]],pa[a[y]]);
			}else{
				swap(b[d[i].x],b[d[i].y]);
			}
		}
		rep(i,1,k){
			vis[c[i]]=0;
		}
	}
}
signed main(){
	int t=1,yh;
	read(yh,t);
	while(t--){
		Yorushika();
	}
}
```

> Code Size = 2025B
