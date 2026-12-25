# P7295 [USACO21JAN] Paint by Letters P

**cdq 分治**做法。

约定 $a_{i,j}$ 表示给定矩阵的第 $i$ 行第 $j$ 列。

容易发现假如我们给四连通的同色块连边，那么容易发现每一笔可以涂完一整个连通块。而方格图建边后必然是平面图。故我们要求的其实就是**矩阵内平面图连通块的数量**。

根据平面图欧拉公式，我们有 $V+F-E-1=A$，其中 $A$ 为平面图连通块数量，$V$ 为点的数量，$F$ 为面的数量（包含外面无限大的平面），$E$ 为边的数量。其实你如果不算外面的平面那么有 $V+F-E=A$。

---

此处简要证明一下平面图欧拉公式。

考虑数学归纳法，容易发现，当 $V=1,E=0$，显然成立。

然后对于任意情况，假设所有 $V'\le V,E'<E$ 的情况都成立。

考虑删掉一条边，那么就有两种情况：

1. 删掉的这条边是桥边（即删掉后变成两个连通块）

那么容易发现它变成了两个更小的情况，面数不变（桥边两侧都是外围无限大的平面），点数不变，边数减一。$V+F-E$ 的值 $+1$，而连通块数量 $+1$，符合条件。

2. 删掉的这条边不是桥边

那么连通块数量不改变。但是由于它不是桥边，那么它两侧的两个面原先必定不连通（因为有至少一边是封闭的）。删掉这条边后变为连通，且变成了一个规模更小的情况。相比新情况，$V+F-E$ 的值不变（$E'=E-1,F'=F-1$），连通块数量不改变，符合条件。

另外容易发现某个连通块内部的“面”里面有另一个连通块其实和两个连通块相互独立是等价的。

---

那么考虑如何维护 $V+F-E$ 的值。

首先 $V$ 最简单，就是矩形大小。

然后是 $E$，容易想到分成纵向边和横向边两种情况求二维前缀和。

具体来说，令 $s_{x,y}=\sum_{i=1}^x\sum_{j=1}^y[a_{i,j}=a_{i-1,j}],s_{x,y}'=\sum_{i=1}^x\sum_{j=1}^y[a_{i,j}=a_{i,j-1}]$。那么容易发现矩形 $(x_1,y_1,x_2,y_2)$ 中的横向边数就是：

$$s_{x_2,y_2}-s_{x_1,y_2}-s_{x_2,y_1-1}+s_{x_1,y_1-1}$$

注意一边是 $x_1$，另一边是 $y_1-1$，因为在 $s$ 的定义中一条横向边是挂在右边的点上的。

同理，纵向边数就是：

$$s_{x_2,y_2}'-s_{x_1-1,y_2}'-s_{x_2,y_1}'+s_{x_1-1,y_1}'$$

加起来即可。

---

接下来是最难搞的 $F$。

$F$ 能分两种情况，一种是 $2\times 2$ 的小方格。

![](https://cdn.luogu.com.cn/upload/image_hosting/r2i756xk.png)

比如上图中间蓝色的那一坨。这种中间**不包含其它点**的面可以直接前缀和维护，挂在右下角上即可。

然后是另一种中间围了其它点的空腔。

![](https://cdn.luogu.com.cn/upload/image_hosting/gjjyd8b7.png)

（其实这就是样例）比如右边红色围着蓝色的就是一个例子。

这个怎么办呢？容易发现对于这样的一个连通块，显然存在一个矩形 $(x_1',y_1',x_2',y_2')$ 恰好包含它。而这个面产生贡献当且仅当询问的矩形恰好完全包含这个矩形，即若有一个询问 $(x_1,y_1,x_2,y_2)$ 满足：$x_1<x_1',y_1<y_1',x_2>x_2',y_2>y_2'$，那么这个面会对对应询问产生贡献。

那么容易发现这是一个四维偏序，考虑 cdq 套 cdq，内层排序后用树状数组解决。

另外，我们还要考虑一下如何找到空腔。这个其实很简单，先枚举是这个空腔是哪个颜色的空腔，比如是 $c$ 颜色。那么就可以把所有 $c$ 颜色视作障碍物，其余视作平地跑 dfs 染色，途中维护四个方向的最值即可。

注意这一种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/ddyfajp1.png)

容易发现，中间的蓝色块虽然不是四连通的，但是也是同一个空穴。所以跑 dfs 染色的时候应该将八连通视作相邻，就不会出问题了。

另外，若某个空腔的边界取到了矩阵的边界，它显然是不可能产生贡献的。

---

此处简要阐述 cdq 套 cdq 怎么实现。

容易发现 cdq 的每一层是把所有点简化成了一个“左边的修改”对“右边的询问”产生贡献的形式。

那么对于第一层分治的每个区间，把左边的所有修改和右边的所有询问取出来，排序后放到新的序列上，然后对新的序列做第二层 cdq 即可。

注意这里有个问题，就是对于第一层（假设第一层是 $x_1$），若存在一修改和一询问的 $x_1$ 相等，那么应该将询问排到前面。因为若连续的 $x_1$ 横跨了第一层分治的某个区间，那么它们都会被取出来。就可能会有 $x_1=x_1'$ 的一对修改和查询产生贡献，而这是我们需要避免的。但只要把询问排到前面就能避免这种情况了，因为若询问被取出了那么对应修改必定不被取出，反之亦然。

---

然后我们就优雅地解决了这个问题，复杂度贼神奇，是 $O(q+nm|\Sigma|+(nm+q)\log^3(nm+q))$，其中第一个 $q$ 是前缀和维护可维护的信息，第二个 $nm|\Sigma|$ 中 $\Sigma$ 表示字符集，这个是寻找空腔的复杂度，第三个是求偏序的复杂度，看起来过不了，但是这个上界取的太松了，空腔数量是卡不到它的。

~~虽然但是，我目前暂居洛谷倒数第二劣解，因为这个解法确实做复杂了。~~

## code

```cpp
#include<bits/stdc++.h>
#define mem(a,b) memset(a,b,sizeof(a))
#define forup(i,s,e) for(int i=(s);i<=(e);i++)
#define fordown(i,s,e) for(int i=(s);i>=(e);i--)
#define y1 y114514
using namespace std;
#define gc getchar()
inline int read(){
    int x=0,f=1;char c;
    while(!isdigit(c=gc)) if(c=='-') f=-1;
    while(isdigit(c)){x=(x<<3)+(x<<1)+(c^48);c=gc;}
    return x*f;
}
#undef gc
const int N=1005,inf=0x3f3f3f3f;
int n,m,q;
int a[N][N];
char str[N];
int e1[N][N],e2[N][N],f[N][N];
struct query{
	int x1,y1,x2,y2,pos;
}qu[N*N+N];//存储询问矩阵与空腔矩阵，pos 为 0 表示是空腔
int cntq;
int ans[N];
int calc(int x1,int y1,int x2,int y2){//计算能前缀和维护的部分
	int _e1=e1[x2][y2]-e1[x1-1][y2]-e1[x2][y1]+e1[x1-1][y1],
		_e2=e2[x2][y2]-e2[x1][y2]-e2[x2][y1-1]+e2[x1][y1-1],
		_f=f[x2][y2]-f[x1][y2]-f[x2][y1]+f[x1][y1],
		_v=(x2-x1+1)*(y2-y1+1);
	return _v+_f-_e1-_e2;
}
int nxt[8][2]={//注意八连通
	{0,1},{1,0},{0,-1},{-1,0},{1,1},{1,-1},{-1,1},{-1,-1}
};
int vis[N][N],u,d,l,r;
void dfs(int x,int y,int co){//dfs 涂色，维护四个方向的最值
	vis[x][y]=1;
	u=max(u,y);d=min(d,y);
	r=max(r,x);l=min(l,x);
	forup(i,0,7){
		int nx=x+nxt[i][0],ny=y+nxt[i][1];
		if(vis[nx][ny]||a[nx][ny]==co||nx<1||nx>n||ny<1||ny>m) continue;
		dfs(nx,ny,co);
	}
}
query seq[N*N+N];
int cnts;
struct BIT{
	int c[N];
	void upd(int x,int k){for(;x<=m;x+=x&-x)c[x]+=k;}
	int sum(int x){int res=0;for(;x>0;x-=x&-x)res+=c[x];return res;}
}mt;
void cdq2(int l,int r){
	if(l>=r) return;
	int mid=(l+r)>>1;
	cdq2(l,mid);cdq2(mid+1,r);
	int ll=l;
	forup(i,mid+1,r){
		if(seq[i].pos!=0){
			while(ll<=mid&&seq[ll].x2<seq[i].x2){
				if(seq[ll].pos==0){
					mt.upd(seq[ll].y2,1);
				}
				++ll;
			}
			ans[seq[i].pos]+=mt.sum(seq[i].y2-1);
		}
	}
	forup(i,l,ll-1){//记得清空树状数组
		if(seq[i].pos==0){
			mt.upd(seq[i].y2,-1);
		}
	}
	inplace_merge(seq+l,seq+mid+1,seq+r+1,[&](query a,query b){
		return a.x2<b.x2;
	});
}
void cdq(int l,int r){
	if(l>=r) return;
	int mid=(l+r)>>1;
	cdq(l,mid);cdq(mid+1,r);
	cnts=0;
	int ll=l;
	forup(i,mid+1,r){//把左侧的修改和右侧的询问取出来
		if(qu[i].pos!=0){
			while(ll<=mid&&qu[ll].y1>qu[i].y1){
				if(qu[ll].pos==0){
					seq[++cnts]=qu[ll];
				}
				++ll;
			}
			seq[++cnts]=qu[i];
		}
	}
	cdq2(1,cnts);
	inplace_merge(qu+l,qu+mid+1,qu+r+1,[&](query a,query b){//归并排序
		return a.y1>b.y1;
	});
}
signed main(){
	n=read();m=read();q=read();
	forup(i,1,n){
		scanf(" %s",str+1);
		forup(j,1,m){
			a[i][j]=(str[j]-'A');
		}
	}
	forup(i,1,n){
		forup(j,1,m){//预处理前缀和
			e1[i][j]=e1[i-1][j]+e1[i][j-1]-e1[i-1][j-1]+(a[i][j]==a[i][j-1]);
			e2[i][j]=e2[i-1][j]+e2[i][j-1]-e2[i-1][j-1]+(a[i][j]==a[i-1][j]);
			f[i][j]=f[i-1][j]+f[i][j-1]-f[i-1][j-1]+(a[i][j]==a[i][j-1]&&a[i][j]==a[i-1][j]&&a[i][j]==a[i-1][j-1]);
		}
	}
	forup(co,0,25){//寻找每个颜色的空腔
		mem(vis,0);
		forup(i,1,n){
			forup(j,1,m){
				if(vis[i][j]||a[i][j]==co) continue;
				u=0,d=inf,l=inf,r=0;
				dfs(i,j,co);
				if(l!=1&&r!=n&&d!=1&&u!=m){
					qu[++cntq]=query{l,d,r,u,0};
				}
			}
		}
	}
	forup(Case,1,q){
		int x1=read(),y1=read(),x2=read(),y2=read();
		qu[++cntq]=query{x1,y1,x2,y2,Case};
		ans[Case]=calc(x1,y1,x2,y2);
	}
	sort(qu+1,qu+cntq+1,[&](query a,query b){
		if(a.x1!=b.x1) return a.x1>b.x1;
		return a.pos>b.pos;//注意把询问排到修改前面
	});
	cdq(1,cntq);
	forup(i,1,q){
		printf("%d\n",ans[i]);
	}
}
```
