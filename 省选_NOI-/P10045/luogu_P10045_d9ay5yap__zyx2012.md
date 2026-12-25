既然要区间加，那一个很自然的想法就是去维护以下多项式：

$$b_{0}+b_{1}x+b_{2}x^2+b_{3}x^{3}+\cdots+b_{r-l+1}x^{r-l+1}=\prod_{i=l}^{r} (a_i+x)$$

这样，查询把 $x=0$ 代入进去，也就是 $b_{0}$，区间加直接代入 $x=k$ 就能获得区间加之后的区间乘积。

然后我们发现，只有前 $20$ 项是有意义的，因为 $x$ 是偶数从 $b_{20}$ 开始无论我们代入什么都是 $0$。

可是这样只能处理单次修改，一旦多次修改就倒闭了。

注意到修改后有：

$$b'_{i}=\sum\limits_{j \geq i} \binom{j}{i}k^{j-i}b_{j}$$

然后我们就发现有意义的不止前 $20$ 项了，所有项都是有意义的。

怎么办呢？既然 $x$ 是偶数救不了这个做法，那我们就让 $a_i$ 全变成偶数，把式子改成：

$$b_{0}+b_{1}x+b_{2}x^2+b_{3}x^{3}+\cdots+b_{r-l+1}x^{r-l+1}=\prod_{i=l}^{r} ((a_i-1)+x)$$

然后查询的时候代入 $x=1$，也就是 $\sum_{i=0}^{r-l+1} b_i$。

接着我们会注意到除了最后 $20$ 项以外，无论 $x$ 是啥剩下的项也已经全部变成 $0$ 了，这样我们就可以只处理最后 $20$ 项。

然后这道题就做完啦！

时间复杂度 $\mathcal{O}((n+q) \log n)$，带个 $400$ 大常数，不过没关系都是连续访问而且可以用与运算代替取模，随便写都能过。

空间复杂度线性，带个 $20$ 倍常数。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;

using i128 = __int128;
using u128 = unsigned __int128;

mt19937_64 mrand((u64)random_device{}() << 32 ^ random_device{}() ^
	chrono::high_resolution_clock::now().time_since_epoch().count());
template<class T = i64,class T2>T rnd(T l,T2 r){
return uniform_int_distribution<T>(l,r)(mrand);}

struct info{
	vector<int> val;
	info &operator *= (const info &oth){
		int len = val.size() + oth.val.size() - 1;
		static vector<int> ans;
		ans.assign(len,0);
		for (int i = max<int>(val.size() - 20,0);i < (int)val.size();i++)
			for (int j = max<int>(oth.val.size() - 20,0);j < (int)oth.val.size();j++)
				(ans[i + j] += (u32)val[i] * oth.val[j] & 1048575) &= 1048575;
		if (len > 20)
			ans.erase(ans.begin(),ans.begin() + len - 20),len = 20;
		val.swap(ans);
		return *this;
	}

	info operator * (info oth) const {return oth *= *this;}
};

u32 comb[(int)2e5 + 10][25];

struct node{
	info v;
	int tag,len;

	void addtag(int x){
		if (!x) return ;
		vector<int> cnt(v.val.size()),&val = v.val;
		int l = val.size();
		tag += x;
		vector<u32> pw(l);
		pw[0] = 1;

		for (int i = 1;i < l;i++) pw[i] = pw[i - 1] * x & 1048575;

		for (int i = len - l;i < len;i++)
			for (int j = i;j < len;j++)
				(cnt[i - len + l] += comb[j][j - i] * pw[j - i] * val[j - len + l] & 1048575) &= 1048575;

		val.swap(cnt);
	}
}a[(int)1e6];

void pushdown(int x){
	a[x << 1].addtag(a[x].tag),a[x << 1 | 1].addtag(a[x].tag),a[x].tag = 0;
}

void update(int x){
	(a[x].v = a[x << 1].v) *= a[x << 1 | 1].v;
}

void build(int x,int l,int r){
	a[x].len = r - l + 2;
	if (l == r){int v;cin >> v;a[x].v = {{v - 1,1}};return ;}
	int mid = l + r >> 1;
	build(x << 1,l,mid);
	build(x << 1 | 1,mid + 1,r);
	update(x);
}

void modify(int x,int l,int r,int vl,int vr,int v){
	if (l == vl&&r == vr){a[x].addtag(v);return ;}
	pushdown(x);
	int mid = vl + vr >> 1;
	if (r <= mid) modify(x << 1,l,r,vl,mid,v);
	else if (l > mid) modify(x << 1 | 1,l,r,mid + 1,vr,v);
	else modify(x << 1,l,mid,vl,mid,v),modify(x << 1 | 1,mid + 1,r,mid + 1,vr,v);
	update(x);
}

u32 query(int x,int l,int r,int vl,int vr){
	if (l == vl&&r == vr){u32 ans = 0;for (auto i:a[x].v.val) ans += i;return ans;}
	pushdown(x);
	int mid = vl + vr >> 1;
	if (r <= mid) return query(x << 1,l,r,vl,mid);
	else if (l > mid) return query(x << 1 | 1,l,r,mid + 1,vr);
	else return query(x << 1,l,mid,vl,mid) * query(x << 1 | 1,mid + 1,r,mid + 1,vr);
}

int main (){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);

	for (int i = 0;i <= (int)2e5;i++){
		comb[i][0] = 1;
		for (int j = 1;j <= i&&j < 25;j++)
			comb[i][j] = comb[i - 1][j] + comb[i - 1][j - 1] & 1048575;
	}

	int n,q;
	cin >> n >> q;

	build(1,1,n);

	for (;q--;){
		int t,l,r;
		cin >> t >> l >> r;

		if (t == 1){
			int k;
			cin >> k;
			modify(1,l,r,1,n,k);
		}else{
			cout << (query(1,l,r,1,n) & 1048575) << '\n';
		}
	}
}
```
