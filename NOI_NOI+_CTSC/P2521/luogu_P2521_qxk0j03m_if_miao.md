注意到我们静态求凸包时，一个点只要现在不在凸包边上则接下来不可能回到凸包边上，从而确保时间复杂度的正确。所以同理，对于删点问题，我们考虑离线下来从后往前做加点，来确保复杂度正确。

出题人良心，只要我们做上凸壳，而且给了边界并且确保了凸壳中至少有三个点。这会让我们省去很多特判。

考虑如何加入一个点，在静态求凸包时我们按照 $x$ 坐标为第一关键字，$y$ 坐标为第二关键字进行了排序，所以在这里我们考虑用 set 来维护这个凸包，方便我们更好地查找插入的这个点应该在哪个范围被插入。

现在我们找到了对于待插入点 $p$，它左边的第一个凸壳上的点 $a$ 和右边的第一个凸壳上的点 $b$。有两种情况：

- $p$ 在凸壳内。我们不需要管这种情况。
- $p$ 在凸壳外。显然此时 $p$ 会作为凸壳的一部分，我们断开 $a,b$ 之间的连边并分别向 $p$ 连一条边。

还有什么没做？

现在我们需要维护凸壳的凸性。对于 $p$，往前找 $a$ 和 $a$ 的前驱 $b$，如果我们发现 $a$ 位于 $bp$ 连线内则 $a$ 应该扔去，断开 $a,b$ 和 $a,p$ 的连线并连接 $bp$，往后更新同理。

同样的每个点只会被加进来一次，扔出去一次，加上 set 本身自带的复杂度，总复杂度是 $O(n\log n)$。

答案长度的维护可以在进行断边连边操作的时候维护。

带 set 的代码一般都难写难调，耐心一点总会有回报的。

```cpp
#include <bits/stdc++.h>
#define int long long
#define Rg register
#define Ri Rg int
#define Il inline
#define vec vector
#define pb push_back
#define fi first
#define se second
#define IT ::iterator
#define lowbit(x) ((x)&(-x))

using namespace std;

typedef double db;
typedef pair<int,int> pii;
const int N=1e5,Inf=1e9;
const db eps=1e-9,pi=3.1416;

int n,m,Q,op[N+5],dx[N+5];
bool del[N+5];
db px,py,ans[N+5],Ans;
struct Vec{
	db x,y;
	Il Vec operator -(const Vec &a){return {x-a.x,y-a.y};}
	Il bool operator <(const Vec &vtmp)const{return x==vtmp.x?y<vtmp.y:x<vtmp.x;}
}pt[N+5];
set<Vec>s;

Il db Cro(Vec a,Vec b){return a.x*b.y-a.y*b.x;}

Il db dir(Vec a,Vec b,Vec c){return Cro(b-a,c-a);}//判断拐的方向，上凸壳的连线是往右拐的，可以用这个判断满不满足凸性

Il db dis(Vec a,Vec b){return sqrt(1.0*(a.x-b.x)*(a.x-b.x)+1.0*(a.y-b.y)*(a.y-b.y));}

Il void add(Vec a){//代码可读性低的。
	set<Vec>IT it=s.upper_bound(a),It=it,tmp;It--;
	if(dir(*It,a,*it)>-eps)return;
	It=s.insert(a).fi;It--;it=s.upper_bound(a);
	Ans=Ans-dis(*It,*it)+dis(*It,a)+dis(*it,a);
	for(;It!=s.begin();It=s.find(a),It--){
		tmp=It;tmp--;
		if(dir(*tmp,*It,a)<eps)break;
		Ans=Ans-dis(*tmp,*It)-dis(*It,a)+dis(*tmp,a);
		s.erase(It);
	}
	for(it=s.upper_bound(a);it!=s.find({n,0});it=s.upper_bound(a)){
		tmp=it;tmp++;
		if(dir(a,*it,*tmp)<eps)break;
		Ans=Ans-dis(a,*it)-dis(*it,*tmp)+dis(a,*tmp);
		s.erase(it);
	}
	return;
}

signed main(){
	scanf("%d%lf%lf%d",&n,&px,&py,&m);
	s.insert({0,0}),s.insert({px,py}),s.insert({n,0});Ans=dis({0,0},{px,py})+dis({px,py},{n,0});
	for(Ri i=1;i<=m;i++)scanf("%lf%lf",&pt[i].x,&pt[i].y);scanf("%d",&Q);
	for(Ri i=1;i<=Q;i++){scanf("%d",&op[i]);if(op[i]==1)scanf("%d",&dx[i]),del[dx[i]]=1;}
	for(Ri i=1;i<=m;i++)if(!del[i])add(pt[i]);
	for(Ri i=Q;i;i--){
		if(op[i]==1)add(pt[dx[i]]);
		else ans[i]=Ans;
	}
	for(Ri i=1;i<=Q;i++)if(op[i]==2)printf("%.2lf\n",ans[i]);
	return 0;
}
```
