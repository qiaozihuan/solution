> 从开题到写完用时 2h，我太菜了。

考虑两条直线在什么时候会存在可以跳下去的情况。

我们不妨设这两条直线分别为 $i,j$，其中，我们要从 $i$ 跳到 $j$ 上，考虑二者的关系。

很显然，我们需要满足 $x1_i\le x1_j \le x2_i \le x1_j$ 且在 $x2_i$ 这个位置直线 $j$ 所取得的 $y$ 值需要小于等于 $y2_i$，我们将这个条件记作条件 $1$。

不难发现我们可以按照 $x1$ 进行排序。

设 $p1$ 表示当前所在的山的编号，用类似于双指针的思路，将满足条件 $1$ 的直线全部加入李超线段树。然后最后在 $x2_i$ 这个位置求解 $y$ 值最大值即可。

注意到加入的是一条条线段，因此会有定义域的问题。为了规避在 $x2_i$ 这个位置求解 $y$ 值最大值时，求解到 $i$ 本身，我们考虑将定义域缩小，即将 $[x1_i,x2_i]$ 改为 $[x1_i,x2_i-1]$。

注意到 $x1,x2$ 的范围达到 $10^9$ 级别，考虑离散化。

需要使用 long double。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
using namespace std;
const int MAXN=2e5+10;
const ld esp=1e-12;
struct Node{ld x1,y1,x2,y2;}a[MAXN];
int n,m,p1=1,p2=1,nodek,ans=1;//p1 表示当前点的位置，p2 表示当前应该加入的线段
int ne1[MAXN],ne2[MAXN],cnt;
ld ol[MAXN<<1];
vector<ld> c;
struct Line{ld k,b;int id;}line[MAXN];
struct LC_Tree{int pos;}tree[MAXN<<3];
namespace LiChao{
	inline ld get_y(int id,ld x){
		if (!id)return -1e18;
		return line[id].k*x+line[id].b;
	}
	inline bool compare(int id1,int id2,ld x){
		ld y1=get_y(id1,x),y2=get_y(id2,x);
		if (y1>y2+esp)return 1;
		if (y2>y1+esp)return 0;
		return id1<id2?1:0;
	}
	inline void insert(int rt,int l,int r,int x){
		int mid=(l+r)>>1;
		bool res=compare(x,tree[rt].pos,ol[mid]);
		if (res)swap(tree[rt].pos,x);
		if (l==r||!x)return;
		bool res1=compare(x,tree[rt].pos,ol[l]),res2=compare(x,tree[rt].pos,ol[r]);
		if (res1)insert(rt<<1,l,mid,x);
		if (res2)insert(rt<<1|1,mid+1,r,x);
	}
	inline void update(int rt,int l,int r,int L,int R,int x){
		if (L<=l&&r<=R)return insert(rt,l,r,x);
		int mid=(l+r)>>1;
		if (L<=mid)update(rt<<1,l,mid,L,R,x);
		if (R>mid)update(rt<<1|1,mid+1,r,L,R,x);
	}
	inline int query(int rt,int l,int r,int pos){
		if (l==r)return tree[rt].pos;
		int mid=(l+r)>>1,res=tree[rt].pos;
		int next=(pos<=mid)?query(rt<<1,l,mid,pos):query(rt<<1|1,mid+1,r,pos);
		return compare(res,next,ol[pos])?res:next;
	}
}
namespace yixing{
	inline bool cmp1(const Node a1,const Node a2){return a1.x1<a2.x1;}
	inline void discrete(){
		sort(c.begin(),c.end());
		c.erase(unique(c.begin(),c.end()),c.end());
		m=c.size();
		for (int i=1;i<=n;i++){
			ne1[i]=lower_bound(c.begin(),c.end(),a[i].x1)-c.begin()+1,ol[ne1[i]]=a[i].x1;
			ne2[i]=lower_bound(c.begin(),c.end(),a[i].x2)-c.begin()+1,ol[ne2[i]]=a[i].x2;
		}
	}
	inline void Main(){
		cin>>n;
		for (int i=1;i<=n;i++){
			cin>>a[i].x1>>a[i].y1>>a[i].x2>>a[i].y2;
			c.push_back(a[i].x1),c.push_back(a[i].x2);
		}
		sort(a+1,a+1+n,cmp1);
		discrete();
		for (int i=1;i<=n;i++)if (a[i].x1==0&&a[i].y1==0){p1=i,p2=i+1;break;}
		while (1){
			while (p2<=n&&a[p2].x1<=a[p1].x2){
				if (a[p2].x2<a[p1].x2){p2++;continue;}
				ld k=(a[p2].y1-a[p2].y2)/(a[p2].x1-a[p2].x2),b=a[p2].y1-k*a[p2].x1;
				line[++cnt]={k,b,p2};
				if (LiChao::get_y(cnt,a[p1].x2)>a[p1].y2+esp){p2++;continue;}
				LiChao::update(1,1,m,ne1[p2],ne2[p2]-1,cnt);
				p2++;
			}
			int id=LiChao::query(1,1,m,ne2[p1]);
			if (!id)break;
			ans++;
			p1=line[id].id;
		}
		cout<<ans<<"\n";
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
/*
5
0 0 4 6
2 2 6 6
4 2 8 4
6 0 12 8
10 2 14 4
*/
```
