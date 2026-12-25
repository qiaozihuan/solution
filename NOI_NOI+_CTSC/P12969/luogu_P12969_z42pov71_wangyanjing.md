注意到，$2 $ 到 $n$ 号餐厅没有本质区别。

那么，我们可以把推荐顺序定为：$\{1,2,3,4,...,n\}$。

记：$S_i = \sum_{j = 1}^i b_j$。

那么，这就要求：$S_n = n-1,\forall i \in [1,n-1],S_i \ge i$。

那么，令所有的 $b_i$ 减 $1$，变为：

$$S_n = -1,\forall i \in [1,n-1],S_i \ge 0$$

要循环位移，考虑破环为链，即令 $b'_{n+i}= b'_i = b_i$。

构造 $S'_i = \sum_{j = 1}^i b'_j$。

那么，$k$ 应该满足：

$$S'_{k+n}-S'_k = -1,\forall i \in [k+1,k+n-1],S'_i - S'_k \ge 0$$

当 $j \in [k+1,n]$ 时：$S'_j = S_j$。  
当 $j \in [n+1,k+n-1]$ 时：$S'_j = S_{j-n} + S_n = S_{j-n} -1$

那么，可以得出结论：

$$\forall j \in [1,n],S_j - S_k - [j < k] \ge 0$$

容易想到让 $S_k$ 尽可能小，尽可能靠左。

记最小值第一次出现的位置为 $pos$，发现 $k$ 只能等于 $pos$，证：

- 当 $k \in [0,pos-1]$ 时：  
  $S_k > S_{pos}$。  
  所以当 $j = pos$ 时：$S_j - S_k - [j<k] = S_j - S_k < 0$。  
  故此情况不成立。
- 当 $k = pos$ 时：  
  $S_{j} \ge S_k$。  
  并且 $\forall j \in [1,pos-1] ,S_j > S_k$。  
  所以此情况成立。
- 当 $k \in [pos+1,n-1]$ 时：   
  当 $j = pos$ 时：$S_j - S_k - [j<k]=  S_j - S_k - 1 < 0$。  
  故此情况不成立。
  
证毕！

那么，交换 $b_x,b_y$ 对 $S$ 的影响为：  
令 $x < y$，$\forall i\in [x,y-1],S_i \leftarrow S_i + (b_y - b_x)$。

总结：要实现一个支持区间加，查区间最小值的第一次出现位置的数据结构，用线段树即可。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5+5;
int n,q,b[N],Sum[N];
struct Info{
	int pos,Mn;
	inline Info operator + (const Info x) const{
		if(Mn ^ x.Mn) return Mn < x.Mn ? (*this) : x;
		return {min(pos,x.pos),Mn};
	}
};
struct Segment_Tree{
	struct Tree{
		int ls,rs;
		Info S;
		int Tag;
		inline void apply(int v){
			S.Mn += v;
			Tag += v;
		}
	}t[N<<1];
	int rt,Id = 0;
	inline void up(int rt){
		t[rt].S = t[t[rt].ls].S + t[t[rt].rs].S;
	}
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return void(t[rt].S = {l,Sum[l]});
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
		up(rt);
	}
	inline void down(int rt){
		int &tg = t[rt].Tag;
		if(tg){
			t[t[rt].ls].apply(tg);
			t[t[rt].rs].apply(tg);
			tg = 0;
		}
	}
	inline void Plus(int rt,int tl,int tr,int ql,int qr,int v){
		if(ql<=tl && tr<=qr) return t[rt].apply(v);
		down(rt);
		int mid = tl + tr >> 1;
		if(ql<=mid) Plus(t[rt].ls,tl,mid,ql,qr,v);
		if(qr>mid) Plus(t[rt].rs,mid+1,tr,ql,qr,v);
		up(rt);
	}
	inline Info Ask(int rt,int tl,int tr,int ql,int qr){
		if(ql<=tl && tr<=qr) return t[rt].S;
		down(rt);
		int mid = tl + tr >> 1;
		if(qr<=mid) return Ask(t[rt].ls,tl,mid,ql,qr);
		if(ql>mid) return Ask(t[rt].rs,mid+1,tr,ql,qr);
		return Ask(t[rt].ls,tl,mid,ql,qr) + Ask(t[rt].rs,mid+1,tr,ql,qr);
	}
}T; 
inline void Out(void){
	if(T.Ask(T.rt,0,n,n,n).Mn != -1) cout << "0 0\n";
	else cout << 1 << ' ' << T.Ask(T.rt,0,n,0,n-1).pos << '\n';
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> q;
	for(int i = 1;i<=n;++i){
		cin >> b[i],--b[i];
		Sum[i] = Sum[i-1] + b[i];
	}
	T.build(T.rt,0,n);
	Out();
	while(q--){
		int x,y;
		cin >> x >> y;
		++x,++y; 
		if(x>y) swap(x,y);
		T.Plus(T.rt,0,n,x,y-1,b[y]-b[x]);
		swap(b[x],b[y]);
		Out(); 
	}
	return 0;
}
```
::::
