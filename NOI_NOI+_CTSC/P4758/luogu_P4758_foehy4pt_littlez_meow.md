小清新计算几何。

[题目指路](https://www.luogu.com.cn/problem/P4758)。

### 题意

给定一个 $n$ 个点组成的折线 $P_1P_2\cdots P_n$，满足 $P_i$ 横坐标严格递增。对于所有 $i\in[1,n-1]$，求出最小的 $j>i$，满足线段 $P_jP_{j+1}$ 在射线 $P_iP_{i+1}$ 上方（不包括射线），不存在则为 $0$。

### 思路

发现线段 $P_jP_{j+1}$ 存在一点严格在射线 $P_iP_{i+1}$ 上方很不好处理。我们需要转化。

如果只是判断一个点那很好做。假设我们找到最小的 $j$ 使得 $P_j$ 严格在其上方，能否说明 $P_{j-1}P_j$ 是最靠左的在其上方的线段呢？

答案是可以。假设还存在更靠左的线段，那么它一定与射线 $P_iP_{i+1}$ 相交，且有一个端点在其上方。这与 $j$ 的最小性矛盾。

问题转化为在每个点集 $\{P_{i+2},P_{i+3},\cdots,P_n\}$ 找到最左边的严格在射线 $P_iP_{i+1}$ 上方的点。

考虑线段树上二分转化为判定性问题。发现如果存在一个点严格在射线 $P_iP_{i+1}$ 上方，那么一定有一个满足条件的点在点集的上凸壳上。这可以凸壳上二分求叉积最值实现。

而每次查询的凸壳又是确定的，可以事先预处理。

时间复杂度 $O(n\log^2n)$。

### 代码

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define ll long long
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
#define lc now<<1,l,(l+r)>>1
#define rc now<<1|1,((l+r)>>1)+1,r
using namespace std;
const int MAXN=1e5+1;
int n;
struct vec{
	int x,y;
	vec(const int&xx=0,const int&yy=0):x(xx),y(yy){}
	vec operator+(const vec&t){
		vec res(x+t.x,y+t.y);
		return res;
	}
	vec operator-(const vec&t){
		vec res(x-t.x,y-t.y);
		return res;
	}
	ll operator*(const vec&t){
		return x*1ll*t.y-y*1ll*t.x;
	}
};
vec p[MAXN];
inline bool cross(int x,int y,int z){
	vec xx(p[y]-p[x]),yy(p[z]-p[x]);
	return yy*xx<0;
}
vector<int>conv[MAXN<<2];
inline void solve(int now,int l,int r){
	int cnt=1,stk[MAXN];
	stk[cnt]=l;
	stk[++cnt]=l+1;
	F(i,l+2,r){
		while(cnt>1&&cross(stk[cnt-1],stk[cnt],i)) --cnt;
		stk[++cnt]=i;
	}
	conv[now].resize(cnt+1);
	F(i,1,cnt) conv[now][i]=stk[i];
	return;
}
void build(int now,int l,int r){
	if(l==r){
		conv[now].resize(2);
		conv[now][1]=l;
		return;
	}
	build(lc);
	build(rc);
	solve(now,l,r);
	return;
}
vec bg,ed;
inline bool check(int now){
	int l=1,r=conv[now].size()-1;
	int res(l);
	while(l<=r){
		int mid((l+r)>>1);
		ll qwq=(p[conv[now][mid]]-bg)*(ed-bg);
		if(qwq<0) return 1;
		if(mid==1||(p[conv[now][mid-1]]-bg)*(ed-bg)>qwq) l=mid+1,res=mid;
		else r=mid-1;
	}
	return (p[conv[now][res]]-bg)*(ed-bg)<0;
}
int query(int now,int l,int r,int pos){
	if(pos<=l){
		if(!check(now)) return 0;
		if(l==r) return l-1;
	}
	if(pos<=((l+r)>>1)){
		int res=query(lc,pos);
		if(res) return res;
	}
	return query(rc,pos);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T; 
	for(cin>>T;T;--T){
		cin>>n;
		F(i,1,n) cin>>p[i].x>>p[i].y;
		build(1,1,n);
		F(i,1,n-2){
			bg=p[i],ed=p[i+1];
			cout<<query(1,1,n,i+2)<<" ";
		}
		cout<<"0\n";
	}
	return 0;
} 
```
