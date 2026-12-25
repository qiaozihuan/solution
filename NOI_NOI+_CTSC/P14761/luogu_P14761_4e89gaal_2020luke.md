看到括号匹配自然想到转换 $\texttt{(,)}\to1/-1$。思考插入新括号是如何影响原序列的，如果是原来的这一段中可以互相匹配的括号那么没有影响，有影响的只有与外面匹配的括号。

那么这个就是找未匹配的右括号和左括号，可以发现最后没有匹配的括号形成的原区间的子序列是 $\texttt{)))(((}$ 这样的，所以想到还未匹配的右括号是前缀和的*前缀最小值*的相反数，还未匹配的左括号是后缀和的*后缀最小值*的值。

可以想到要用数据结构维护这样的序列。考虑到有插入，可以写成平衡树，维护的信息稍微有点复杂，可以写非旋的 FHQ-Treap。维护子树里的 $sum$ 和前缀和前缀最小，后缀和后缀最大。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define rep(i,X,Y) for (int i=(X);i<=(Y);++i)
#define per(i,X,Y) for (int i=(X);i>=(Y);--i)
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fi first
#define se second
#define VI vector<int>
#define VL vector<ll>
#define ALL(X) X.begin(),X.end()
#define pb push_back
#define eb emplace_back
const bool MUL=false;
const int N=4e5+10;

int q;
mt19937 rd(2026);
namespace Treap {
	int siz[N], val[N], ls[N], rs[N], pri[N];
    int sum[N],lmn[N],rmx[N];
    int cnt = 0, root = 0;
	void push_up(int x) {
		siz[x] = siz[ls[x]] + siz[rs[x]] + 1;
        sum[x]=sum[ls[x]]+sum[rs[x]]+val[x];
        if(!ls[x]&&!rs[x]) {
            lmn[x]=min(0,val[x]);
            rmx[x]=max(0,val[x]);
        } else {
            lmn[x]=rmx[x]=0;
        }
        if(ls[x]) {
            lmn[x]=min(lmn[x],lmn[ls[x]]);
            lmn[x]=min(lmn[x],sum[ls[x]]+val[x]);
            rmx[x]=max(rmx[x],rmx[ls[x]]+val[x]+sum[rs[x]]);
        } if(rs[x]) {
            rmx[x]=max(rmx[x],rmx[rs[x]]);
            rmx[x]=max(rmx[x],sum[rs[x]]+val[x]);
            lmn[x]=min(lmn[x],lmn[rs[x]]+val[x]+sum[ls[x]]);
        }
	}
    int newnode(int x) {
        cnt++; val[cnt]=sum[cnt]=x;
        siz[cnt]=1;
        lmn[cnt]=min(0,x); rmx[cnt]=max(0,x);
        pri[cnt]=rd();
        return cnt;
    }
	void Split(int rt, int k, int &rt1, int &rt2) {     //按照 rank 进行拆分
		if(!rt) return (void)(rt1 = rt2 = 0);
		if(k <= siz[ls[rt]]) {
			Split(ls[rt], k, rt1, rt2);
			ls[rt] = rt2;
			push_up(rt);
			rt2 = rt;
		} else {
			Split(rs[rt], k - siz[ls[rt]] - 1, rt1, rt2);
			rs[rt] = rt1;
			push_up(rt);
			rt1 = rt;
		}
	}
	int Merge(int rt1, int rt2) {       //合并两棵树
		if(!rt1) return rt2;
		if(!rt2) return rt1;
		if(pri[rt1] < pri[rt2]) {
			rs[rt1] = Merge(rs[rt1], rt2);
			push_up(rt1);
			return rt1;
		} else {
			ls[rt2] = Merge(rt1, ls[rt2]);
			push_up(rt2);
			return rt2;
		}
	}
	int Rank(int rt, int v) {       //返回<=k 的值的个数
		if(!rt) return 0;
		else if(v < val[rt]) return Rank(ls[rt], v);
		else return siz[ls[rt]] + Rank(rs[rt], v) + 1;
	}
	void Insert(int v) {        //插入
		val[++cnt] = v, pri[cnt] = rd(), siz[cnt] = 1;
		int rk = Rank(root, v), rt1 = 0, rt2 = 0;
		Split(root, rk, rt1, rt2);
		root = Merge(Merge(rt1, cnt), rt2);
	}
	void Delelte(int v) {       //删除
		int rk = Rank(root, v);
		int rt1 = 0, rt2 = 0, rt3 = 0, c = 0;
		Split(root, rk, rt1, rt2);
		Split(rt1, rk - 1, rt3, c);
		root = Merge(rt3, rt2);
	}
	int Kth(int k) {            //返回第 k 小的数
		int rt1 = 0, rt2 = 0, rt3 = 0, c = 0;
		Split(root, k, rt1, rt2);
		Split(rt1, k - 1, rt3, c);
		root = Merge(rt3, Merge(c, rt2));   //这一步先 rt3,c 还是先 c,rt2 是没有影响的
		return val[c];
	}
	int Pre(int v) {        //前继
		return Kth(Rank(root, v - 1));
	} 
	int Nxt(int v) {        //后继
		return Kth(Rank(root, v) + 1);
	}
} using namespace Treap;
int Solve() {
    cin>>q;
    while(q--) {
        int l,r; cin>>l>>r;
        int rt1,rt2,rt3;
        if(l==r) {
            cout<<0<<'\n';
            Split(root,l,rt1,rt2);
            root=Merge(Merge(rt1,Merge(newnode(1),newnode(-1))),rt2);
        } else {
            Split(root,r,rt2,rt3);
            Split(rt2,l,rt1,rt2);
            cout<<2*(-lmn[rt2]+rmx[rt2])<<'\n';
            rt2=Merge(newnode(1),rt2);
            rt2=Merge(rt2,newnode(-1));
            root=Merge(Merge(rt1,rt2),rt3);
        }
    }
    return 0;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    // freopen("test.in", "r", stdin); freopen("test.out", "w", stdout);
    int T=1; if(MUL) cin>>T; while (T--) { Solve(); }
    return 0;
}
```
::::
