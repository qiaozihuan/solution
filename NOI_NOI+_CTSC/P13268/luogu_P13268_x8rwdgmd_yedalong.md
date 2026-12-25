有意思啊。

考虑用时为 $n$ 最多能分辩 $f_n$ 个食品。

所以我们就是要找到一个最小的 $mid$，使得 $f_{mid}\ge n$，二分即可。

我们继续。考虑将 $f_n$ 个食品分为两堆，一堆剩余时间为 $n-A$，另一堆剩余时间为 $n-B$，所以我们有：
$$
f_n=f_{n-A}+f_{n-B}
$$
思考一下边界，显然我们有：
$$
f_n=
\begin{cases}
1 & 0\le n<A\\
f_{n-A}+1 & A\le n<B\\
f_{n-A}+f_{n-B} & n\ge B
\end{cases}
$$

注意到 $0\le n<B$ 时我们都有 $1$ 的贡献。

我们可以把上面的递推式等价地刻画成：
$$
\sum_{0\le n-xA-yB<B}\binom{x+y}{y}
$$
为什么呢？当其在 $[0,B)$ 之间时，每种情况有 $1$ 的贡献，然后呢，对于固定的 $x$ 和 $y$，我们一共有 $\binom{x+y}{y}$ 种操作顺序。

然后呢，我们大致地可以刻画出答案上界为 $(A+B)\log n$，代入计算 $y\le \log n$，大概是这么个范围。

枚举即可。$O(\log n)$。

代入可以解出 $x$ 的范围，应该是 $\lfloor\frac{n-(y+1)B}{A}\rfloor<x\le\lfloor\frac{n-yB}{A}\rfloor$，即为 $\lfloor\frac{n-(y+1)B}{A}\rfloor+1\le x\le\lfloor\frac{n-yB}{A}\rfloor$，令其为 $[l,r]$。

现在我们要较快速地计算 $\sum_{x=l}^r\binom{x+y}{y}$。  
观察到这个玩意儿的变化很有规律，所以我们可以通过推导算出它的 $O(1)$ 公式。

:::info[前置]{open}
$$
\binom{m}{m}+\binom{m+1}{m}+...+\binom{m+n}{m}=\binom{n+m+1}{m+1}
$$
通过组合意义感性地证明一下。  
我们现在有 $n+m+1$ 个小球，要分成 $m+1$ 组（可以有剩）。  
根据插板法，如果没有剩，方案数为 $\binom{n+m}{m}$。  
但是可以有剩，等价于多一个球，多分一组，所以我们有 $\binom{n+m+1}{m+1}$。
:::

代入到这个公式中，就相当于做了个前缀和，得到：
$$
\sum_{x=l}^r\binom{x+y}{y}=\binom{y+r+1}{y+1}-\binom{y+l}{y+1}
$$
注意到 $r$ 和 $l$ 可能很大，然后 $y$ 是 $\log$ 级别的，我们根据组合公式直接暴力算就可以了，$O(\log n)$。

然后可能爆 `__int128`，需要高精，我偷懒了，，，

时间复杂度 $O(T\log^3 n)$，可以通过此题。

:::warning[此代码并没使用高精度，无法通过此题（已验证正确性）]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
int T,n,a,b,l,r,ans;
__int128 C(int n,int m){
	if(n<m||m<0) return 0;
	__int128 res=1;
	for(int i = n;i>n-m;i--) res*=i;
	for(int i = 1;i<=m;i++) res/=i;
	return res;
}
bool check(int x){
	__int128 sum=0;
	for(int y = 0;y<=__lg(n)+1;y++){
		int l=(x-(y+1)*b)/a+1,r=(x-y*b)/a;
		if(l<=r) sum+=C(y+r+1,y+1)-C(y+l,y+1);
	}
	return sum>=n;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
    for(int i = 1;i<=T;i++){
		cin>>n>>a>>b;
		l=0,r=(a+b)*__lg(n);
		while(l<=r){
			int mid=l+r>>1;
			if(check(mid)) r=mid-1,ans=mid;
			else l=mid+1;
		}
        cout<<"Case #"<<i<<": "<<ans<<'\n';
	}
	return 0;
}
:::
:::success[豆包根据我的代码改编的高精度代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long

// 高精度非负整数
struct BigInt {
    vector<int> d;
    BigInt() {}
    BigInt(long long x) {
        if (x == 0) d.push_back(0);
        else while (x) {
            d.push_back(x % 10);
            x /= 10;
        }
    }
    BigInt operator+(const BigInt &oth) const {
        BigInt res;
        int carry = 0;
        for (int i = 0; i < d.size() || i < oth.d.size() || carry; i++) {
            int a = (i < d.size()) ? d[i] : 0;
            int b = (i < oth.d.size()) ? oth.d[i] : 0;
            int s = a + b + carry;
            res.d.push_back(s % 10);
            carry = s / 10;
        }
        return res;
    }
    // 保证 *this >= oth
    BigInt operator-(const BigInt &oth) const {
        BigInt res;
        int borrow = 0;
        for (int i = 0; i < d.size(); i++) {
            int a = d[i] - borrow;
            int b = (i < oth.d.size()) ? oth.d[i] : 0;
            if (a < b) {
                a += 10;
                borrow = 1;
            } else borrow = 0;
            res.d.push_back(a - b);
        }
        while (res.d.size() > 1 && res.d.back() == 0) res.d.pop_back();
        return res;
    }
    bool operator>=(const BigInt &oth) const {
        if (d.size() != oth.d.size()) return d.size() > oth.d.size();
        for (int i = (int)d.size() - 1; i >= 0; i--) {
            if (d[i] != oth.d[i]) return d[i] > oth.d[i];
        }
        return true;
    }
};

BigInt C(int n, int m) {
    if (n < m || m < 0) return BigInt(0);
    // C(n,m) = C(n,n-m)，优化计算次数
    m = min(m, n - m);
    BigInt res(1);
    for (int i = 1; i <= m; i++) {
        // res = res * (n - m + i) / i
        // 先乘后除，组合数一定整除
        long long mul = n - m + i;
        // 乘 mul
        {
            long long carry = 0;
            for (auto &x : res.d) {
                long long val = 1LL * x * mul + carry;
                x = val % 10;
                carry = val / 10;
            }
            while (carry) {
                res.d.push_back(carry % 10);
                carry /= 10;
            }
        }
        // 除以 i
        {
            long long rem = 0;
            vector<int> nd;
            for (int j = (int)res.d.size() - 1; j >= 0; j--) {
                rem = rem * 10 + res.d[j];
                nd.push_back(rem / i);
                rem %= i;
            }
            reverse(nd.begin(), nd.end());
            while (nd.size() > 1 && nd.back() == 0) nd.pop_back();
            res.d.swap(nd);
        }
    }
    return res;
}

int T, n, a, b, l, r, ans;

bool check(int x) {
    BigInt sum(0);
    for (int y = 0; y <= __lg(n) + 1; y++) {
        int L = (x - (y + 1) * b) / a + 1;
        int R = (x - y * b) / a;
        if (L <= R) {
            BigInt c1 = C(y + R + 1, y + 1);
            BigInt c2 = C(y + L, y + 1);
            sum = sum + (c1 - c2);
        }
    }
    return sum >= BigInt(n);
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    cin >> T;
    for (int i = 1; i <= T; i++) {
        cin >> n >> a >> b;
        l = 0, r = (a + b) * __lg(n);
        ans = 0;
        while (l <= r) {
            int mid = l + r >> 1;
            if (check(mid)) {
                r = mid - 1;
                ans = mid;
            } else {
                l = mid + 1;
            }
        }
        cout << "Case #" << i << ": " << ans << '\n';
    }
    return 0;
}
