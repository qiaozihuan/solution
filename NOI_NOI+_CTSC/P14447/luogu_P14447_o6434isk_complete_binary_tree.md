首先考虑静态怎么做。

如果我们找到了攻击力最高的 $a_x$，那么剩下的 $b_i \leq a_x$ 的怪兽 $i$ 全能被消灭。

而怪兽 $x$ 可能可以消灭。

具体地，由于最后会剩下 $b_i > a_x$ 的怪兽，假设这些怪兽攻击力的最大值是 $a_{\max}$。

此时如果 $b_x\leq a_{\max}$，那么就能被消灭。

然而这样并不是最优的，因为 $b_i<a_x$ 中的怪兽有一些是满足 $b_i<b_x$ 且 $a_i\ge b_x$ 的，在让怪兽 $x$ 消灭其他怪兽时留下这个怪兽 $i$，然后让怪兽 $i$ 消灭怪兽 $x$，这样最后需要消灭的怪兽就变成了 $i$，因此 $a_{\max}$ 可以更小。

显然我们可能还能再找出怪兽 $j$ 满足 $b_j<b_i$ 且 $a_j\ge b_i$，于是可以重复下去直到找不到为止。

此时我们记这个怪兽的防御力为 $b_{\min}$，于是只要满足 $a_{\max}>b_{\min}$ 即可。

现在考虑动态维护。

考虑对 $b_i$ 值域建线段树。我们需要知道区间 $\max\{a_i\}$ 以及其对应的 $b_i$、区间内怪兽个数，还有最大怪兽防御力为 $b_x$ 的时候可以找到的最小 $b_{\min}$。

前两个很好维护，最后一个考虑维护这段区间内最大的 $a_i$ 和最后能找到的最小 $b_{\min}$。

合并的时候考虑以下三种情况：

- $a_{i,ls}\ge a_{i,rs}$：右儿子没什么用，可以直接继承自左儿子；

- $a_{i,ls}<b_{\min,rs}$：左儿子没什么用（接不上），可以直接继承自右儿子；

- 其他情况：左右儿子能接上，所以 $b_{\min}=b_{\min,ls},a_i=a{i,rs}$。

然后就做完了。

需要对 $a_i,b_i,x_i,y_i$ 进行离散化。可能存在 $b_i$ 相同的情况，用 `multiset` 存并取最大值更新。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=32e5+5;
int n,q,a[N],b[N],tmp[N],len;
multiset<int>st[N];
struct tree{
	int mxa,b;
	int lb,ra;
	int cnt;
	tree():mxa(0),b(0),lb(0),ra(0),cnt(0){}
	tree operator+(const tree&x)const{
		tree c=tree();
		if(mxa>=x.mxa)c.mxa=mxa,c.b=b;
		else c.mxa=x.mxa,c.b=x.b;
		if(ra<x.lb)c.lb=x.lb,c.ra=x.ra;
		else if(ra>=x.ra)c.ra=ra,c.lb=lb;
		else c.ra=x.ra,c.lb=lb;
		c.cnt=cnt+x.cnt;
		return c;
	}
}t[N<<2];
void build(int x,int l,int r){
	if(l==r){
		if(st[l].size()){
			t[x].mxa=t[x].ra=*--st[l].end();
			t[x].lb=t[x].b=l;
			t[x].cnt=st[l].size();
		}
		else t[x]=tree();
		return;
	}
	int mid=l+r>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
	t[x]=t[x<<1]+t[x<<1|1];
}
void update(int x,int pos,int sl,int sr){
	if(sl==sr){
		if(st[sl].size()){
			t[x].mxa=t[x].ra=*--st[sl].end();
			t[x].lb=t[x].b=sl;
			t[x].cnt=st[sl].size();
		}
		else t[x]=tree();
		return;
	}
	int mid=sl+sr>>1;
	if(pos<=mid)update(x<<1,pos,sl,mid);
	else update(x<<1|1,pos,mid+1,sr);
	t[x]=t[x<<1]+t[x<<1|1];
}
tree query(int x,int l,int r,int sl,int sr){
	if(l>r)return tree();
	if(sl>=l&&sr<=r)return t[x];
	int mid=sl+sr>>1;
	tree ans=tree();
	if(l<=mid)ans=ans+query(x<<1,l,r,sl,mid);
	if(r>mid)ans=ans+query(x<<1|1,l,r,mid+1,sr);
	return ans;
}
inline void query(){
	tree tn=t[1];
	int mxa=tn.mxa,b=tn.b,bb=b;
	tree tl=query(1,1,b-1,1,len);
	tree tr=query(1,mxa+1,len,1,len);
	//cerr<<mxa<<' '<<b<<'\n';
	if(tl.ra>=b)b=tl.lb;
	if(tr.mxa>=b)cout<<tr.cnt<<'\n';
	else cout<<tr.cnt+(b>mxa?0:1)<<'\n';
}
struct ask{
	int v,x,y;
}qu[N];
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;++i){
		cin>>a[i]>>b[i];
		tmp[i*2-1]=a[i],tmp[i*2]=b[i];
	}
	for(int i=1;i<=q;++i){
		int v,x,y;
		cin>>v>>x>>y;
		qu[i]={v,x,y};
		tmp[n*2+i*2-1]=x,tmp[n*2+i*2]=y;
	}
	sort(tmp+1,tmp+n*2+q*2+1);len=unique(tmp+1,tmp+n*2+q*2+1)-tmp-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(tmp+1,tmp+len+1,a[i])-tmp,b[i]=lower_bound(tmp+1,tmp+len+1,b[i])-tmp;
	for(int i=1;i<=q;++i)qu[i].x=lower_bound(tmp+1,tmp+len+1,qu[i].x)-tmp,qu[i].y=lower_bound(tmp+1,tmp+len+1,qu[i].y)-tmp;
	for(int i=1;i<=n;++i)st[b[i]].insert(a[i]);
	build(1,1,len);
	query();
	for(int i=1;i<=q;++i){
		int v=qu[i].v,x=qu[i].x,y=qu[i].y;
		st[b[v]].erase(st[b[v]].find(a[v]));
		update(1,b[v],1,len);
		a[v]=x,b[v]=y;
		st[b[v]].insert(a[v]);
		update(1,b[v],1,len);
		query();
	}
	return 0;
}
```
