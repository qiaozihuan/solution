不需要吉老师线段树的做法。

# 思路

大力分块+压位。

### 修改操作

块内维护这个块内的升序排列，整块修改只需要二分出位置，或者直接暴力弹出比修改值小的数就行，均摊下来是对的。
散块就暴力做，重构。

### 查询操作

查询操作相当于两种，一个是区间异或和，这个我们用分块维护是相当平凡的。

另一个是区间中有多少个数某一位是 1 。这个有点麻烦，因为我们直接维护的话，复杂度是 $O(n\sqrt {n \log n} \log n) $ ，这个 $\log$ 是在根号外面的，而且没法塞进去，过不去，好难过。

那怎么办。我们发现维护的东西，相当于是 30 个最大值为块长的东西，于是我们可以把块长设为 255 ，然后 30 个这种东西压成 2 个 int128，我们就可以把按位维护的 log 去掉了，只剩下一个排序的 $\log$ /庆祝 。

然后我们就以一个大约是 $O(\frac{n^2}{B})$ 的神秘复杂度过了这题，B 是块长，这里是 255，因为要把 30 个块长压成两个 __int128 最大只能是 255 了。

常数有点大，需要精细实现一下。编译器还得选高级一点的，最后洛谷最大点 2.94s 过了，QOJ 好快，最大点不到 2s，CF 好慢，怎么卡常都过不去，sad。

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
template <class T_key, class T_val>
class hash_map {
private:
    static const int sz = 1000019;
    static const uint64_t C = (uint64_t)(4e18 * acos(0)) | 71;

    int cnt = 0, i;
    # define head __hed
    # define next __nxt
    int head[sz], next[sz];
    T_key key[sz];
    T_val val[sz];

    inline int h(uint64_t x) const {
        return __builtin_bswap64(x * C) % sz;
    }
public:
    T_val& operator[](T_key n) {
        int pos = h((uint64_t)n);
        for (i = head[pos]; i && key[i] != n; i = next[i]);
        if (!i) {
            next[++cnt] = head[pos];
            head[pos] = i = cnt;
            key[i] = n;
        }
        return val[i];
    }
    void clear() {
        for (i = 1; i <= cnt; i++) {
            head[h((uint64_t)key[i])] = 0;
            key[i] = T_key();
            val[i] = T_val();
            next[i] = 0;
        }
        cnt = 0;
    }
};
mt19937 rnd(chrono::system_clock::now().time_since_epoch().count());
int randint(int l, int r) { return rnd()%(r-l+1) + l; }
const int B = 250; // !!!
int N, Q, A[1<<18];
struct node{
	__int128 x,y;
	friend node operator+(const node& a,const node& b){
        node res;
		res.x=a.x+b.x;
		res.y=a.y+b.y;
		return res;
	}
	friend node operator-(const node& a,const node& b){
        node res;
		res.x=a.x-b.x;
		res.y=a.y-b.y;
		return res;
	}
    friend node operator*(const node& a,int b){
        node res;
		res.x=a.x*b;
		res.y=a.y*b;
		return res;
	}
	int val(int p){
		if(p<15) {
			return (int)((x>>(p*8))&255);
		}else {
			return (int)((y>>((p-15)*8))&255);
		}
	}
	void clear(){
		x=y=0;
	}
};
node get(int x){
	node res; 
	res.x=0; res.y=0;
	for(int i=0;i<15;++i) {
		if((x>>i)&1) {
			res.x|=((__int128)1<<(i*8));
		}
	}
	for(int i=15;i<30;++i) {
		if((x>>i)&1) {
			res.y|=((__int128)1<<((i-15)*8));
		}
	}
	return res;
} 
hash_map<int,node>mp;
struct Block {
	vector<pair<int, int>> q;
	Block() {
		q.reserve(B + 3);
	}
	int l, r, sz, tag, sum ,lazy{};
	node cc;
	int calc(int x, int y) { return y & 1 ? x : 0; }
	void add(int v, int c) {
		sum ^= calc(v, c);
		cc=cc+mp[v]*c;
	}
	void del(int v, int c) {
		sum ^= calc(v, c);
		cc=cc-mp[v]*c;
	}
	void init(int tl, int tr) {
		l = tl, r = tr, sz = r-l+1, tag = 0, sum = 0;
		q.clear(); cc.clear();
		for (int i = l; i <= r; i++) {
			q.push_back({A[i], 1});
			add(A[i], 1);
		}
		sort(q.rbegin(), q.rend());
		vector<pair<int,int>> nq; nq.reserve(B + 3);
		for (auto [v, c] : q) {
			if (nq.size() && v == nq.back().first) {
				nq.back().second += c;
			} else {
				nq.push_back({v, c});
			}
		}
		swap(q, nq);
	}
	void rebuild(int t) {
        if(!t) {
            lazy=1;
            return;
        }
        if(!(t&&lazy)) return;
        lazy=0;
		for (int i = l; i <= r; i++) {
			A[i] = max(A[i], tag);
		}
		init(l, r);
	}
	void chkmax(int v) {
		tag = max(tag, v);
		int c = 0;
		while (q.size() && q.back().first <= v) {
			c += q.back().second;
			del(q.back().first, q.back().second);
			q.pop_back();
		}
		if (c) {
			q.push_back({v, c});
			add(v, c);
		}
		// cerr << "ccc " << cc[29] << '\n';
	}
} blk[2010];
int tot = 0, bid[1<<18];
int qry(int i) {
	int b = bid[i];
	return max(A[i], blk[b].tag);
}
int main() {
    register int op, l, r, x,i,h,ans,bl,br,sg;
	ios::sync_with_stdio(false), cin.tie(nullptr); 
	cin >> N >> Q;
	// N = 200000, Q = 200000;
	for (i = 1; i <= N; i++) {
		cin >> A[i];
		mp[A[i]]=get(A[i]);
		// A[i] = randint(0,(1<<30)-1);
	}
	for (l = 1; l <= N; l += B) {
		r = min(N, l+B-1);
		++tot;
		blk[tot].init(l, r);
		for (int i = l; i <= r; i++) {
			bid[i] = tot;
		}
	}
    
	while (Q--) {
		cin >> op >> l >> r >> x; 
		mp[x]=get(x);
		// op = randint(1,2), l = randint(1,N), r = randint(l,N), x = randint(1,(1<<30)-1);
		bl = bid[l], br = bid[r];
		if (op == 1) {
			if (bl == br) {
				for (i = l; i <= r; i++) {
					A[i] = max(A[i], x);
				}
				blk[bl].rebuild(0);
			} else {
				for (i = l; i <= blk[bl].r; i++) {
					A[i] = max(A[i], x);
				}
				for (i = blk[br].l; i <= r; i++) {
					A[i] = max(A[i], x);
				}
				blk[bl].rebuild(0), blk[br].rebuild(0);
				for (i = bl+1; i < br; i++) {
					blk[i].chkmax(x);
				}
			}
			// for (int i = 1; i <= tot; i++) {
			// 	cerr << "blk " << blk[i].l << " " << blk[i].r << '\n';
			// 	for (int j = 0; j < 30; j++) {
			// 		cerr << "  " << j << ": " << blk[i].cc[j] << "\n";
			// 	}
			// }
		} else {
            sg=0;
			// cerr << "qqqq\n";
			if (bl == br) {
				blk[bl].rebuild(1);
				for (i = l; i <= r; i++)
					sg ^= max(A[i], blk[bl].tag);
			} else {
				blk[bl].rebuild(1), blk[br].rebuild(1);
				for (i = l; i <= blk[bl].r; i++)
					sg ^= qry(i);
				for (i = blk[br].l; i <= r; i++)
					sg ^= qry(i);
				for (i = bl+1; i < br; i++)
					blk[i].rebuild(1),sg ^= blk[i].sum;
			}
			sg ^= x;
			if (!sg) {
				cout << "0\n";
			} else {
				h = __lg(sg);
				ans = x >> h & 1;
				if (bl == br) {
					// cerr << "q1\n";
					for (i = l; i <= r; i++)
						ans += qry(i) >> h & 1;
				} else {
					// cerr << "q2\n";
					for (i = l; i <= blk[bl].r; i++)
						ans += qry(i) >> h & 1;
					for (i = blk[br].l; i <= r; i++)
						ans += qry(i) >> h & 1;
					// cerr << "aa = " << ans << '\n';
					for (i = bl + 1; i < br; i++) {
						// cerr << "?? " << blk[i].l << " " << blk[i].r << '\n';
						// cerr << "blk " << i << " " << h << " c = " << blk[i].cc[h] << '\n';
						ans += blk[i].cc.val(h);
					}
				}
				cout << ans << '\n';
			}
		}
	}
	cerr << "TTT " << 1. * clock() / CLOCKS_PER_SEC << '\n';
	return 0;
}
```

# 致谢

分块思路由我提供，分块代码由我的队友 [@apocryphal](https://www.luogu.com.cn/user/108616) 大神完成，查询操作的条件转换，也是 apocryphal 大神完成的。压位的思路、压位代码由我完成。
