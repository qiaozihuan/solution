## 题意

给定 $n$ 个点，每个点 $i$ 对于 $k\in\{-1,0,1\}$，向 $y_j=y_i-k,x_j>x_i$ 的 $x_j$ 最小的点连边，不存在就不连。求连出来的图的最小染色数 $\textmd{Ans}$。$n\le1000$，保证所有 $x$ 互不相同。

## 分析

首先 $\textmd{Ans}=1$ 是简单的，此时图中不能有任何边。

不难发现 $\textmd{Ans}=2$ 时就等价于原图是一个二分图。

到这里已经能解决掉 $\textmd{Ans}\le2$ 的情况了。

我们声称这个图是一个平面图。

:::info[证明]

假设上行的 $A,C$ 和下行的 $B,D$ 连出的两条边 $AD,BC$ 相交，且 $x_A<x_C$，那么必然有 $x_B<x_D$。如果 $x_A<x_B$，$B$ 就会成为 $A$ 的最近右邻，否则 $A$ 就会成为 $B$ 的最近右邻。两种情况都不合法。

:::

我们声称该图所有的有界面都是三角形。

:::info[证明]

考虑从右往左加点，现在要加入 $P$，令它的同行右邻是 $R$，上下两行的右邻是 $U,D$。分 $R$ 是否存在讨论。

1. 若 $r$ 存在。此时若 $R,U$ 同时存在，根据题意，$P,R,U$ 之间一定两两连边。$P,R,D$ 同理。
2. 若 $R$ 不存在。则 $P$ 对是否形成三角形没有影响，因为它最多连出 $2$ 条边。

:::

所以 $\textmd{Ans}\le4$。

那么我们考虑如何区分 $\textmd{Ans}=3$ 和 $\textmd{Ans}=4$。

定义内部点为不在无界面边界上的点，我们声称 $\textmd{Ans}=3$ 当且仅当图中不含奇度的内部点。

:::info[证明]

必要性显然。前面我们证明过了所有的有界面都是三角形，如果含有奇度点就一定会出现像轮子一样的东西，那么它最外面一圈一定是一个奇环，这就导致这个环需要用 $3$ 种颜色染色。中间的点又不能与其他点颜色相同，所以必须再用一种颜色。

考虑充分性。先考虑一个点双连通分量。显然它的外边界是环，内部都是三角形。

任选一个三角形，把顶点染上三种颜色，然后跨过公共边向相邻三角形扩展。显然新点的颜色是唯一确定的，因为公共边的两个端点颜色不同。

但是这样可能出问题的是：沿不同的路线扩展回来，在某个顶点处得到不同的颜色。

我们重构一下这个图，把三角形当成点，把公共边当成边。得到的新图中，每个有界面都对应原图的一个内部点。因为不存在奇度点，所以绕这个点一圈时，邻点颜色交替，最后会回到原来的颜色。

考虑更大的回路。任意回路可以一步步走过它内部的小环，分解为很多小环和沿边折返，所以不会产生矛盾。

证毕。

:::

现在考虑如何判断 $P$ 是内部点。

设 $L,R$ 为 $P$ 同行的最近左、右邻，$U,D$ 是上下两行的最近右邻。我们声称 $P$ 是内部点当且仅当 $L,R,U,D$ 均存在。

:::info[证明]

必要性显然。经过简单的画图发现，若 $L,R,U,D$ 中缺少任意一个，$P$ 就一定不是内部点。

考虑充分性。显然因为 $U$ 存在，$L$ 一定会与上面一行有连边。$D$ 同理，$L$ 一定会与下面一行有连边。因为 $R$ 的存在，上面一行和下面一行一定会与 $P$ 所在的一行连边。这样 $P$ 就是内部点了。

:::

现在问题来到了如何求一个点的度数。

设上下两行在区间 $(x_L,x_P)$ 内一共有 $k$ 个点，显然 $\deg(X)=k+4$。$k$ 是可以通过在上下两行二分得到的。

这样我们对每个点只做常数次二分，所以时间复杂度是 $O(n\log n)$ 的，可以通过。

我们回顾一下整个过程就可以发现其实图中的环一定是奇环，所以 $\textmd{Ans}=2$ 的时候图中不能存在环，那么只需要判是否是森林即可，应该可以减少一点码量。

## code

码风奇烂无比请见谅。

```cpp
//略去了火车头
#define _FF(_Name,_Begin,_End) for(auto _Name=(_Begin);_Name<(_End);_Name++)
using _Pi=_P<int>;
int t,n,xx[1005],yy[1005],m,c,ans,fa[1005],k,u,v,x,y,idx,xl,k1,k2,rc[55];
_Pi r[55][1005],*it,*it1,*it2,*it3,*it4;
int fd(int x){
	if(fa[x]==x){
		return x;
	}
	return fa[x]=fd(fa[x]);
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>t;
	_FF(cas,1,t+1){
		cin>>n;
		_FF(i,0,55){
			rc[i]=0;
		}
		_FF(i,1,n+1){
			cin>>xx[i]>>yy[i];
			r[yy[i]][rc[yy[i]]++]=make_pair(xx[i],i);
			fa[i]=i;
		}
		_FF(i,0,55){
			sort(r[i],r[i]+rc[i]);
		}
		m=0;
		c=n;
		_FF(i,1,n+1){
			x=xx[i];
			y=yy[i];
			it=upper_bound(r[y],r[y]+rc[y],make_pair(x,n+1));
			if(it!=r[y]+rc[y]){
				m++;
				u=fd(i);
				v=fd(it->second);
				if(u!=v){
					fa[u]=v;
					c--;
				}
			}
			if(y>1){
				it=upper_bound(r[y-1],r[y-1]+rc[y-1],make_pair(x,n+1));
				if(it!=r[y-1]+rc[y-1]){
					m++;
					u=fd(i);
					v=fd(it->second);
					if(u!=v){
						fa[u]=v;
						c--;
					}
				}
			}
			if(y+1<55){
				it=upper_bound(r[y+1],r[y+1]+rc[y+1],make_pair(x,n+1));
				if(it!=r[y+1]+rc[y+1]){
					m++;
					u=fd(i);
					v=fd(it->second);
					if(u!=v){
						fa[u]=v;
						c--;
					}
				}
			}
		}
		if(m==0){
			ans=1;
		}else if(m==n-c){
			ans=2;
		}else{
			ans=3;
			_FF(i,1,n+1){
				x=xx[i];
				y=yy[i];
				it=lower_bound(r[y],r[y]+rc[y],make_pair(x,0));
				idx=it-r[y];
				if(idx==0||idx==rc[y]-1){
					continue;
				}
				xl=r[y][idx-1].first;
				if(y<=1||upper_bound(r[y-1],r[y-1]+rc[y-1],make_pair(x,n+1))==r[y-1]+rc[y-1]){
					continue;
				}
				if(y+1>=55||upper_bound(r[y+1],r[y+1]+rc[y+1],make_pair(x,n+1))==r[y+1]+rc[y+1]){
					continue;
				}
				it1=upper_bound(r[y-1],r[y-1]+rc[y-1],make_pair(xl,n+1));
				it2=lower_bound(r[y-1],r[y-1]+rc[y-1],make_pair(x,0));
				k1=it2-it1;
				it3=upper_bound(r[y+1],r[y+1]+rc[y+1],make_pair(xl,n+1));
				it4=lower_bound(r[y+1],r[y+1]+rc[y+1],make_pair(x,0));
				k2=it4-it3;
				k=k1+k2;
				if((k&1)!=0){
					ans=4;
					break;
				}
			}
		}
		cout<<"Case #"<<cas<<": "<<ans<<'\n';
	}
	return 0;
}
```
