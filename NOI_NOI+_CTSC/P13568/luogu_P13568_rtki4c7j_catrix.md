模拟赛题，很有意思，这里提供一种 FWT 做法（目前全站最优解 101ms）。

首先欧拉函数是积性函数，且有一种乘积形式：

$$
\varphi(n) = n\prod_{p \mid n}\left(1 - \frac{1}{p}\right)
$$

然后由于 $a_i \leq 3000$，每个数至多含一个大于 $\sqrt{3000}$ 的质因子。我们以 $53$ 为界，$\le 53$ 的质数恰好 $16$ 个，称为小质数；$>53$ 的称为大质数。利用上面的乘积形式，对于每一个 $a_i$ 我们将其拆成两个部分：

- 一部分 $\text{msk}$ 表示包含哪些小质数，$16$ 位状压，状态数 $2^{16}$ 完全可以接受。
- 一部分 $\text{prod}$ 表示去除大质数后的剩余部分（只含小质数因子的乘积）。

显然需要分类讨论。如果 $a_i$ 没有任何大质数因子，那么这样的数贡献直接就是：

$$
\varphi(a_i) = a_i\prod_{p \mid a_i}\left(1 - \frac{1}{p}\right)
$$

如果包含大质数，设这个因子为 $P$，记 $a_i = P \cdot r$（注意 $P > 53$ 意味着 $P^2 > 3000$，所以大质数指数只能是 $1$），其中 $r$ 只包括小质数。贡献通过欧拉函数的积性得到：

$$
\varphi(a_i) = \varphi(P) \cdot \varphi(r) = (P-1) \cdot r\prod_{p \mid r}\left(1 - \frac{1}{p}\right)
$$

到这里单点的式子就清楚了。

然后看别的题解好像是要 DP 处理合并的，但我 DP 太依托了，场上硬瞪发现这个东西可以写成生成函数。

具体来说，对于任意子集 $S$，总贡献：

$$
\varphi\!\left(\prod_{i \in S} a_i\right) = \left(\prod_{i \in S} a_i\right) \prod_{p \mid \prod_{i \in S} a_i} \left(1 - \frac{1}{p}\right)
$$

拆成两部分：数值乘积，和 $(1-\frac{1}{p})$ 因子积。因子积只跟最终掩码有关，可以留到最后再乘。先看数值乘积部分。

无大质数的那些数，每个提供一个 $(\text{msk}, \text{prod})$ 对。考虑子集选择：可以选 $0$ 个、$1$ 个、多个相同的数，选若干个数值贡献就是这些 $\text{prod}$ 乘起来。如果有 $c$ 个完全相同的 $(\text{msk}, \text{prod})$，那么这一组的数值生成函数就是 $(1 + \text{prod})^c$。这组数一旦出现，最终掩码必然包含 $\text{msk}$，所以这一组的贡献要作用到 $\text{msk}$ 的所有超集上，这个做起来是简单的。

含大质数的数，按 $P$ 分组处理。同一组内的数也只有 $(\text{msk}, \text{prod})$ 对，合并后生成函数是 $(1 + P \cdot \text{prod})^c$，同样作用到超集上。但大质数本身还会带来一个 $\frac{P-1}{P}$ 的因子 —— 回顾前面单点的式子，$\varphi(P) = P-1$ 而数值部分我们带着 $P$ 走的，所以要补上这个比值。对于某个确定的掩码，在子集中选了含 $P$ 的数时，超集上的数值乘积需要乘上 $\frac{P-1}{P}$；如果完全没选含 $P$ 的数，就没贡献。则最终数值贡献可以表示成：

$$
\left(1 - \frac{P-1}{P}\right) \cdot 1 + \frac{P-1}{P} \cdot (\prod_{i \in S_P}(1 + P \cdot \text{prod}_i))
$$

前面一项的 $1$ 就是什么都不选的情况。两项合起来就是这一层大质数在该掩码上的数值总乘积。对所有大质数依次做，逐层乘到全局的数值乘积上去。

此时得到的是一个超集和的形式 —— 每个掩码位置存的是它所有超集的数值乘积。用 FWT 做一次子集反演，就得到每个掩码恰好的数值乘积。最后预处理一下 $\prod (1-\frac{1}{p})$ 在算贡献的时候乘上去做完了。

时间复杂度 $O(n\sqrt{\max a_i} + 2^K \cdot K)$。

下面是代码：

```cpp
#include <bits/stdc++.h>
#define st first
#define nd second
#define int long long
using namespace std;

const int mod = 998244353, lim = 53, maxk = 16, mmsk = 1 << maxk;

int n;
vector<int> a;
vector<int> sphi(mmsk);
vector<int> inv(maxk);
unordered_map<int, int> pbit;

int primes[maxk] = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53};

int qpow(int a, int b) {

    int res = 1;

    while(b) {

        if(b & 1) 
            res = res * a % mod;

        a = a * a % mod;
        b >>= 1;
    }
    return res;
}

void init() {
    for(int i = 0; i < maxk; i ++) {
        pbit[primes[i]] = i;

        inv[i] = qpow(primes[i], mod - 2);
    }
    
    sphi[0] = 1;

    for(int msk = 1; msk < mmsk; msk ++) {

        int lb = msk & -msk;
        int bit = __builtin_ctz(lb);

        assert(bit >= 0 && bit < maxk);

        int fact = (1 - inv[bit] + mod) % mod;
        sphi[msk] = sphi[msk ^ lb] * fact % mod;
    }
}

void FWT(vector<int>& f, int flg) {

    for(int len = 1; len < mmsk; len <<= 1) {

        for(int i = 0; i < mmsk; i += len << 1) {

            for(int j = 0; j < len; j ++) {

                if(flg == 1) 
                    f[i + j + len] = (f[i + j + len] + f[i + j]) % mod;
                else 
                    f[i + j + len] = (f[i + j + len] - f[i + j] + mod) % mod;

            }
        }
    }
}

pair<int, int> fact(int x) {
    assert(x >= 1 && x <= 3000);
    int msk = 0, prd = 1;


    for(int i = 2; i * i <= x; i ++) {
        if(x % i == 0) {
            int cnt = 0;

            while(x % i == 0) 
                x /= i, cnt ++;
            
            if(i <= lim) {
                assert(pbit.count(i));
                msk |= (1 << pbit[i]);
                prd = prd * qpow(i, cnt) % mod;
            }
        }
    }

    if(x > 1) {

        if(x <= lim) {

            assert(pbit.count(x));

            msk |= (1 << pbit[x]);
            prd = prd * x % mod;
        }
    }

    return {msk, prd};
}

signed main() {

    //freopen("phi.in", "r", stdin);
    //freopen("phi.out", "w", stdout);
    
    init();
    
    cin >> n;

    assert(n >= 1 && n <= 2000);

    a.resize(n);

    for(int i = 0; i < n; i ++) {
        cin >> a[i];
        assert(a[i] >= 1 && a[i] <= 3000);
    }
    
    map<int, vector<pair<int, int>>> cnt1;
    vector<pair<int, int>> cnt2;
    
    for(int i : a) {
        int tmp = i, maxx = 1;
        pair<int, int> res = fact(i);
        int msk = res.st, prd = res.nd;
        
        for(int j : primes) {
            while(tmp % j == 0) tmp /= j;
        }
        if(tmp > 1) 
            maxx = tmp;
        
        if(maxx == 1) 
            cnt2.push_back({msk, prd});
        else 
            cnt1[maxx].push_back({msk, prd});
    }
    
    vector<int> dt(mmsk, 1);
    
    map<pair<int, int>, int> cnt0;
    
    for(auto i : cnt2) {
        int msk = i.st, prd = i.nd; 
        cnt0[{msk, prd}] ++;
    }
    
    for(auto& i : cnt0) {

        pair<int, int> key = i.st;

        int c = i.nd;
        int msk = key.st, prd = key.nd;
        int val = qpow((1 + prd) % mod, c);

        
        int sup = msk;
        do {
            dt[sup] = dt[sup] * val % mod;
            sup = (sup + 1) | msk;
        } while(sup < mmsk);
    }
    
    for(auto& i : cnt1) {
        int p = i.st;
        auto& dx = i.nd;
        
        int inv1 = qpow(p, mod - 2);
        int fact = (p - 1) * inv1 % mod;
        int comp = (1 - fact + mod) % mod;
        
        map<pair<int, int>, int> cnt;

        for(auto& j : dx) {
            int msk = j.st, prd = j.nd;
            cnt[{msk, prd}] ++;
        }
        
        vector<int> cnt3(mmsk, 1);

        for(auto& j : cnt) {

            pair<int, int> key = j.st;

            int c = j.nd;
            int msk = key.st, prd = key.nd;
            int val = qpow((1 + p * prd % mod) % mod, c);
            
            int sup = msk;


            do {
                cnt3[sup] = cnt3[sup] * val % mod;
                sup = (sup + 1) | msk;
            } while(sup < mmsk);
        }
        
        for(int k = 0; k < mmsk; k ++) 
            dt[k] = dt[k] * (comp + fact * cnt3[k] % mod) % mod;
    }
    
    FWT(dt, -1);
    
    int ans = 0;
    for(int i = 0; i < mmsk; i ++) {

        assert(dt[i] >= 0 && dt[i] < mod);

        ans = (ans + dt[i] * sphi[i]) % mod;
    }
    
    cout << ans << '\n';
    return 0;
}

```
