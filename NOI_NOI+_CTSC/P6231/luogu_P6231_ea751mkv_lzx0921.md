[题目](https://www.luogu.com.cn/problem/P6231)

这么复杂的东西，考虑用 Splay 维护。

:::info[reach]

判断 $x$ 与 $y$ 是否联通，本质就是判断 $x$ 与 $y$ 是否在同一棵 Splay 树上，可以拿 Splay 树上的最左边的点判断是否一样。

:::

:::info[add]

判断是否联通，同 reach。

可以维护一个度数数组辅助判断是否合法。

边权写起来复杂，直接新建一个节点把边权转化为点权，然后相连。

这里默认 $x$ 在左子树，$y$ 在右子树。

此时 $x$ 左子树不一定空，但是 $x$ 一定是它所在的链的端点，也就是 $x$ 的左右子树一定有一个为空，而我们是不需要顺序的，所以可以交换左右子树，然后连起来即可，$y$ 同理。

:::

:::info[del]

判断是否联通，同 reach。

$x$,$y$ 以及它们的边 $z$，三点一定连续的，旋上来删掉。

:::

:::info[change]

判断是否联通，同 reach。

$x$,$y$ 以及它们的边 $z$，三点一定连续的，旋上来修改。

:::

:::info[dest]

判断是否联通，同 reach。

把 $x$，$y$ 旋上来，总时间就是 $y$ 子树内的权值和（因为这些点都要走到），如果 $y$ 在左子树，那么终点就是最左边的（最小的），否则就是最右边的（最大的）。

:::

最后时间复杂度 $O(Q\log N)$。

:::success[code]

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int (i)=(l);(i)<=(r);++(i))
#define per(i,r,l) for(int (i)=(r);(i)>=(l);--(i))
using namespace std;
using ll = long long;
const int N=5e5+5;
int n,q;
class Splay{
private:
	int tot,d[N];
	struct tree{int ch[2],f,sum,val;bool r;}t[N];
	#define ch(x,op) t[x].ch[op]
	#define fa(x) t[x].f
	#define sum(x) t[x].sum
	#define rev(x) t[x].r
	#define val(x) t[x].val
	void up(int x){sum(x)=sum(ch(x,0))+sum(ch(x,1))+val(x);}
	void push(int x){if(x)swap(ch(x,0),ch(x,1)),rev(x)^=1;}
	void down(int x){if(x&&rev(x))push(ch(x,0)),push(ch(x,1)),rev(x)=0;}
	void rotate(int x){
		int y=fa(x),z=fa(y),k=ch(y,1)==x,w=ch(x,k^1);
		if(z)ch(z,ch(z,1)==y)=x;
		ch(x,k^1)=y;ch(y,k)=w;
		if(w)fa(w)=y;
		fa(x)=z;fa(y)=x;
		up(y);up(x);
	}
	void splay(int x,int f=0){
		static int st[N];int tp=0,cx=x;
		while(cx)st[++tp]=cx,cx=fa(cx);
		while(tp)down(st[tp--]);
		while(fa(x)^f){
			int y=fa(x),z=fa(y);
			if(z^f)rotate(ch(z,1)==y^ch(y,1)==x?x:y);
			rotate(x);
		}
	}
	int findrt(int x){
		splay(x);
		while(ch(x,0))down(x),x=ch(x,0);
		return x;
	}
	bool link(int x,int y,int z){
		if(d[x]==2||d[y]==2)return false;
		if(findrt(x)==findrt(y))return false;
		d[x]++;d[y]++;
		splay(x);splay(y);
		t[++tot]={};val(tot)=z;
		if(ch(x,1))push(x);
		if(ch(y,0))push(y);
		ch(tot,0)=x;ch(tot,1)=y;
		fa(x)=fa(y)=tot;
		return up(tot),true;
	}
	bool Empty(int x){return x&&(!ch(x,0))&&(!ch(x,1));}
	bool del(int x,int y){
		if(findrt(x)^findrt(y))return false;
		splay(x);splay(y,x);
		if(Empty(ch(y,1)))ch(y,1)=0;
		else if(Empty(ch(y,0)))ch(y,0)=0;
		else return false;d[x]--;d[y]--;
		fa(y)=0;ch(x,ch(x,1)==y)=0;
		return up(y),up(x),true;
	}
	bool modify(int x,int y,int z){
		if(findrt(x)^findrt(y))return false;
		splay(x);splay(y,x);
		if(Empty(ch(y,1)))val(ch(y,1))=z,up(ch(y,1));
		else if(Empty(ch(y,0)))val(ch(y,0))=z,up(ch(y,0));
		else return false;
		return up(y),up(x),true;
	}
	pair<int,int> query(int x,int y){
		if(findrt(x)^findrt(y))return {-1,-1};
		splay(x);splay(y,x);
		int res=sum(y);bool k=ch(x,1)==y;
		while(ch(y,k))down(y),y=ch(y,k);
		return {y,res};
	}
	#undef ch
	#undef fa
	#undef sum
	#undef rev
	#undef val
public:
	Splay():tot(0){}
	void build(){t[++tot]={};d[tot]=0;}
	void put(bool p){puts(p?"OK":"ERROR");}
	void Link(int x,int y,int z){put(link(x,y,z));}
	void Del(int x,int y){put(del(x,y));}
	void reach(int x,int y){puts(findrt(x)==findrt(y)?"YES":"NO");}
	void change(int x,int y,int z){put(modify(x,y,z));}
	void dest(int x,int y){auto r=query(x,y);if(~r.first)cout<<r.first<<" "<<r.second<<'\n';else put(false);}
}S;
string op;
int x,y,z;
void solve(){
	cin>>n>>q;
	rep(i,1,n)S.build();
	while(q--){
		cin>>op>>x>>y;if(op[2]=='l')op[0]='D';
		switch(op[0]){
			case 'a':cin>>z;S.Link(x,y,z);break;
			case 'D':S.Del(x,y);break;
			case 'c':cin>>z,S.change(x,y,z);break;
			case 'd':S.dest(x,y);break;
			case 'r':S.reach(x,y);break;
		}
	}
}
int main(){
//	freopen("a.in","r",stdin);
//	freopen("a.out","w",stdout);
	solve();
}
```

:::
