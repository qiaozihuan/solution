看见题解区全是树剖，实际上这题能用复杂度更优的全局平衡二叉树解决。

[题目链接](https://www.luogu.com.cn/problem/P7671)

题意：维护一棵带点权 $\{a_i\}$ 的树，修改是区间加，查询要求回答对于所有 $x\to y$ 路径上的点 $i$ 的 $\frac{s(s+1)}{2}a_i$ 之和，其中 $s$ 是 $i$ 到 $y$ 的距离，支持强制在线和可持久化。

首先推式子，不妨以结点 $1$ 为根，设 $z$ 是 $x,y$ 的最近公共祖先，对于 $z\to y$ 上的点，他们的贡献为

$$ \frac{1}{2}(d_y(d_y+1)\sum_{i} a_i-(2d_y+1)\sum_{i} d_ia_i+\sum_{i} d_i^2a_i)  $$

对于 $x\to z$ 上的点，他们的贡献为

$$ \frac{1}{2}((d_y-2d_z)(d_y-2d_z+1)\sum_{i} a_i+(2d_y-4d_z+1)\sum_{i} d_ia_i+\sum_{i} d_i^2a_i) $$

其中 $d_x$ 为结点 $x$ 的深度，过程略。容易发现我们需要维护出树上路径的 $\sum a_i,\sum d_ia_i,\sum d_i^2a_i$，我们知道在树结构静态的情况下维护路径信息的最优在线数据结构为全局平衡二叉树（[点击此处了解全局平衡二叉树](https://blog.csdn.net/ez_lcw/article/details/123574885)），考虑如何将其可持久化。

实际上全局平衡二叉树对于每条重链都用一棵静态平衡树来维护，平衡树上的信息可以套路化地 path copy，但是有 $O(n)$ 棵平衡树需要维护，每次查询平衡树需要调用平衡树的根，所以平衡树的根也需要可持久化地记录。如果使用可持久化数组，每次操作复杂度就退化为 $O(\log^2 n)$，考虑降低维护根的复杂度。

我们将每个重链的顶部拿出来，每个结点向他父亲所在重链的链顶连边，容易发现重链之间的关系形成了一棵高度不超过 $\lceil \log_2 n+1 \rceil$ 的树，可以简称为重链树。我们还不能对重链树 path copy（不使用 fat copy 因为复杂度也会退化），因为某个结点的儿子个数可能是 $O(n)$ 的，考虑改造这棵树的结构，使得重链之间的关系依然能被方便地表达，并且每个结点的儿子个数是 $O(1)$。

再次仿照全局平衡二叉树的构造策略，算出重链树每个结点的子树大小，对于每个结点的儿子集合建立平衡树，每次选取由子树大小决定的加权中位数作为根，这个结点再向平衡树的根连边。在这样建出来的新树中，每个结点最多有三个儿子，且每个结点的深度不超过 $2\lceil \log_2 n+1 \rceil$，其祖先集合包含了所有应当被操作的链顶。

于是我们对所有平衡树与被全局平衡过的重链树进行 path copy 就能将全局平衡二叉树可持久化，时间复杂度 $O((n+m)\log n)$，空间复杂度 $O(n+m\log n)$。

为了减小常数使用了标记永久化，平衡树空间应该开 $12$ 倍（修改操作的两个端点每个要跳 $2 \log_2 n$ 次，每层最多遍历两个平衡树结点，跳到同一条链后要修改 $4\log_2 n$ 个结点的信息），重链树空间开 $4$ 倍，实际应该远到不了这个上界。目前时空双最优解，但是代码实现繁琐无比！下面给个参考


```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;

const int MAXN=1e5,inv2=10080251,MOD=20160501;
const int LOGN=18,BSIZ=MAXN+MAXN*12*LOGN,HSIZ=MAXN+MAXN*4*LOGN;

inline int Read()
{
	int res;char c;
	while(1) {c=getchar();if('0'<=c && c<='9') {res=c-'0';break;}}
	while(1) {c=getchar();if('0'<=c && c<='9') res=res*10+c-'0';else break;}
	return res;
}
void Print(int x)
{
	if(x<10) {putchar(x+'0');return;}
	int y=x/10;
	Print(y),putchar(x-10*y+'0');
}
inline int mul(int a,int b) {return 1ll*a*b%MOD;}
inline int plu(int a,int b)
{
	int res=a+b;
	if(res>=MOD) res-=MOD;
	return res;
}
inline int sub(int a,int b)
{
	int res=a-b;
	if(res<0) res+=MOD;
	return res;
}

int n,m,A[MAXN+5];
vector<int> Tree[MAXN+5],hct[MAXN+5];
int fa[MAXN+5],Size[MAXN+5],depth[MAXN+5],Head[MAXN+5],Mson[MAXN+5],sz[MAXN+5];
int lin[MAXN+5],qua[MAXN+5];
inline int LIN(int L,int R) {return sub(lin[R],lin[L-1]);}
inline int QUA(int L,int R) {return sub(qua[R],qua[L-1]);}

void CalMsg(int now)
{
	depth[now]=depth[fa[now]]+1;
	Size[now]=1;
	for(int i=0,rear;i<Tree[now].size();i++)
	{
		rear=Tree[now][i];
		if(rear==fa[now]) continue;
		fa[rear]=now;
		CalMsg(rear);
		Size[now]+=Size[rear];
	}
}
void TCP(int now,int Top)
{
	Head[now]=Top;
	for(int i=0,rear;i<Tree[now].size();i++)
	{
		rear=Tree[now][i];
		if(rear==fa[now]) continue;
		if(Size[rear]>Size[Mson[now]]) Mson[now]=rear;
	}
	if(Mson[now]) TCP(Mson[now],Top);
	for(int i=0,rear;i<Tree[now].size();i++)
	{
		rear=Tree[now][i];
		if(rear==fa[now] || rear==Mson[now]) continue;
		TCP(rear,rear);
	}
}
inline int LCA(int a,int b)
{
	while(Head[a]!=Head[b])
	{
		if(depth[Head[a]]<depth[Head[b]]) swap(a,b);
		a=fa[Head[a]];
	}
	if(depth[a]<depth[b]) return a;
	return b;
}
void CalSZ(int now)
{
	sz[now]=1;
	for(int i=0;i<hct[now].size();i++) CalSZ(hct[now][i]),sz[now]+=sz[hct[now][i]];
}

int Lson[BSIZ+5],Rson[BSIZ+5];
int cnt[MAXN+5],sum[BSIZ+5][3],bstnum;
int LT[BSIZ+5],val[BSIZ+5];

int BuildBST(int L,int R)
{
	int mid=(Size[L]-Size[Mson[R]]+1)>>1;
	for(int i=L;1;i=Mson[i]) if(Size[L]-Size[Mson[i]]>=mid) {mid=i;break;}
	cnt[mid]=1;
	sum[mid][0]=A[mid];
	sum[mid][1]=mul(depth[mid],A[mid]);
	sum[mid][2]=mul(mul(depth[mid],depth[mid]),A[mid]);
	val[mid]=A[mid];
	if(L!=mid)
	{
		Lson[mid]=BuildBST(L,fa[mid]);
		cnt[mid]+=cnt[Lson[mid]];
		sum[mid][0]=plu(sum[mid][0],sum[Lson[mid]][0]);
		sum[mid][1]=plu(sum[mid][1],sum[Lson[mid]][1]);
		sum[mid][2]=plu(sum[mid][2],sum[Lson[mid]][2]);
	}
	if(mid!=R)
	{
		Rson[mid]=BuildBST(Mson[mid],R);
		cnt[mid]+=cnt[Rson[mid]];
		sum[mid][0]=plu(sum[mid][0],sum[Rson[mid]][0]);
		sum[mid][1]=plu(sum[mid][1],sum[Rson[mid]][1]);
		sum[mid][2]=plu(sum[mid][2],sum[Rson[mid]][2]);
	}
	return mid;
}
int bstroot[HSIZ+5],ori[MAXN+5],hctnum;
int hctroot[MAXN+5],Son[HSIZ+5][3],hctfa[MAXN+5];
int BuildHCT(int x,int L,int R)
{
	int mid=0,now;
	for(int i=L;i<=R;i++) mid+=sz[hct[x][i]];
	mid=(mid+1)>>1;
	for(int i=L;1;i++) {mid-=sz[hct[x][i]]; if(mid<=0) {mid=i,now=ori[hct[x][i]];break;}}
	if(L<mid) hctfa[Son[now][1]=BuildHCT(x,L,mid-1)]=now;
	if(mid<R) hctfa[Son[now][2]=BuildHCT(x,mid+1,R)]=now;
	return now;
}
void Build(int now)
{
	int Bot=now; while(Mson[Bot]) Bot=Mson[Bot];
	bstroot[ori[now]]=BuildBST(now,Bot);
	if(hct[now].empty()) return;
	hctfa[Son[ori[now]][0]=BuildHCT(now,0,hct[now].size()-1)]=ori[now];
	for(int i=0;i<hct[now].size();i++) Build(hct[now][i]);
}

int Plus(int a,int b,int QL,int QR,int v)
{
	int mid=depth[a],L=mid-cnt[Lson[a]],R=mid+cnt[Rson[a]];
	if(QR<L || R<QL) return b;
	int res=++bstnum,l=max(L,QL),r=min(R,QR);
	sum[res][0]=plu(sum[b][0],mul(r-l+1,v));
	sum[res][1]=plu(sum[b][1],mul(LIN(l,r),v));
	sum[res][2]=plu(sum[b][2],mul(QUA(l,r),v));
	LT[res]=LT[b];
	val[res]=val[b];
	if(QL<=L && R<=QR)
	{
		LT[res]=plu(LT[res],v);
		Lson[res]=Lson[b];
		Rson[res]=Rson[b];
		return res;
	}
	Lson[res]=Plus(Lson[a],Lson[b],QL,QR,v);
	if(QL<=mid && mid<=QR) val[res]=plu(val[res],v);
	Rson[res]=Plus(Rson[a],Rson[b],QL,QR,v);
	return res;
}

struct Triple
{
	int a,b,c;
	void operator += (const Triple &x) {a=plu(a,x.a),b=plu(b,x.b),c=plu(c,x.c);}
};
Triple GetSum(int a,int b,int QL,int QR)
{
	int mid=depth[a],L=mid-cnt[Lson[a]],R=mid+cnt[Rson[a]];
	if(QR<L || R<QL) return Triple{0,0,0};
	if(QL<=L && R<=QR) return Triple{sum[b][0],sum[b][1],sum[b][2]};
	int l=max(L,QL),r=min(R,QR);
	Triple res=Triple{mul(r-l+1,LT[b]),mul(LIN(l,r),LT[b]),mul(QUA(l,r),LT[b])};
	res+=GetSum(Lson[a],Lson[b],QL,QR);
	if(QL<=mid && mid<=QR) res+=Triple{val[b],mul(mid,val[b]),mul(mul(mid,mid),val[b])};
	res+=GetSum(Rson[a],Rson[b],QL,QR);
	return res;
}

int opl[MAXN+5],opr[MAXN+5];
int Excute(int a,int b,int v)
{
	if(!opl[a]) return b;
	int res=++hctnum;
	if(opl[a]>0) bstroot[res]=Plus(bstroot[a],bstroot[b],opl[a],opr[a],v);
	else bstroot[res]=bstroot[b];
	opl[a]=0;
	Son[res][0]=Excute(Son[a][0],Son[b][0],v);
	Son[res][1]=Excute(Son[a][1],Son[b][1],v);
	Son[res][2]=Excute(Son[a][2],Son[b][2],v);
	return res;
}
inline int Modify(int T,int a,int b,int v)
{
	for(int i=ori[Head[a]];i;i=hctfa[i]) opl[i]=-1;
	for(int i=ori[Head[b]];i;i=hctfa[i]) opl[i]=-1;
	while(Head[a]!=Head[b])
	{
		if(depth[Head[a]]<depth[Head[b]]) swap(a,b);
		opl[ori[Head[a]]]=depth[Head[a]];
		opr[ori[Head[a]]]=depth[a];
		a=fa[Head[a]];
	}
	if(depth[a]<depth[b]) swap(a,b);
	opl[ori[Head[a]]]=depth[b];
	opr[ori[Head[a]]]=depth[a];
	return Excute(hctroot[0],hctroot[T],v);
}
Triple Work(int a,int b)
{
	if(!opl[a]) return Triple{0,0,0};
	Triple res;
	if(opl[a]>0) res=GetSum(bstroot[a],bstroot[b],opl[a],opr[a]);
	else res=Triple{0,0,0};
	opl[a]=0;
	res+=Work(Son[a][0],Son[b][0]);
	res+=Work(Son[a][1],Son[b][1]);
	res+=Work(Son[a][2],Son[b][2]);
	return res;
}
inline Triple Query(int T,int a,int b)//(b,a]
{
	for(int i=ori[Head[a]];i;i=hctfa[i]) opl[i]=-1;
	while(Head[a]!=Head[b])
	{
		opl[ori[Head[a]]]=depth[Head[a]];
		opr[ori[Head[a]]]=depth[a];
		a=fa[Head[a]];
	}
	if(a!=b)
	{
		opl[ori[Head[a]]]=depth[b]+1;
		opr[ori[Head[a]]]=depth[a];
	}
	return Work(hctroot[0],hctroot[T]);
}

int main()
{
	n=Read(),m=Read();
	for(int i=1,u,v;i<n;i++)
	{
		u=Read(),v=Read();
		Tree[u].push_back(v);
		Tree[v].push_back(u);
	}
	for(int i=1;i<=n;i++) A[i]=Read();
	CalMsg(1),TCP(1,1);
	ori[1]=++hctnum;
	for(int i=2;i<=n;i++) if(Head[i]==i) hct[Head[fa[i]]].push_back(i),ori[i]=++hctnum;
	CalSZ(1),Build(1),bstnum=n;
	hctroot[0]=1;
	for(int i=1;i<=n;i++) lin[i]=plu(lin[i-1],i),qua[i]=plu(qua[i-1],mul(i,i));
	int now=0,T=0;
	for(int opt,x,y,z,delta,lst=0;m--;)
	{
		opt=Read();
		if(opt==1)
		{
			x=Read()^lst,y=Read()^lst,delta=Read();
			hctroot[++T]=Modify(now,x,y,delta);
			now=T;
		}
		else if(opt==2)
		{
			x=Read()^lst,y=Read()^lst;
			z=LCA(x,y);
			Triple res=Query(now,y,z);
			lst=plu(sub(mul(mul(depth[y],depth[y]+1),res.a),mul(2*depth[y]+1,res.b)),res.c);
			res=Query(now,x,fa[z]);
			int tmp=depth[y]-2*depth[z];
			lst=plu(lst,mul(mul(tmp,tmp+1),res.a));
			if(tmp>=0) lst=plu(lst,mul(2*tmp+1,res.b));
			else lst=plu(lst,mul(2*tmp+1+MOD,res.b));
			lst=mul(plu(lst,res.c),inv2);
			Print(lst),putchar('\n');
		}
		else now=Read()^lst;
	}
	return 0;
}
```
