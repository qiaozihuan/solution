太妙了。

求最大值，于是二分答案。问题转化为判断两串有无长度为 $x$ 的公共子串。

考虑哈希。由于本题与字母本身无关，所以哈希函数需要支持区分不同字母和区分不同位置出现的字母。

于是我们将每个数的位置与该数上一次出现的位置之差当作系数，进行多项式哈希。

我们使用滑动窗口，每次减掉左侧去掉的位置的贡献，加上右侧加上的位置的贡献，就可以得到每一个区间的哈希值。用一个 `map` 存储即可。

时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const ull base=131;
const int N=1e5+2,M=30;
ull pw[N];
ull hs[N],ht[N];
int pres[N],pret[N];
int nxts[N],nxtt[N];
int ls[M],lt[M];
map<ull,bool> mp;
int n,m;

bool check(int x){
    mp.clear();
    ull ans=0;
    for(int i=1; i<=x; i++) if(pres[i]) ans+=(i-pres[i])*pw[x-i];
    mp[ans]=1;
    for(int l=1,r=x+1; r<=n; l++,r++){
        if(nxts[l]<=r-1) ans-=(nxts[l]-l)*pw[r-1-nxts[l]];
        ans*=base;
        if(pres[r]>=l+1) ans+=(r-pres[r]);
        mp[ans]=1;
    }
    ans=0;
    for(int i=1; i<=x; i++) if(pret[i]) ans+=(i-pret[i])*pw[x-i];
    if(mp[ans]) return 1;
    for(int l=1,r=x+1; r<=m; l++,r++){
        if(nxtt[l]<=r-1) ans-=(nxtt[l]-l)*pw[r-1-nxtt[l]];
        ans*=base;
        if(pret[r]>=l+1) ans+=(r-pret[r]);
        if(mp[ans]) return 1;
    }
    return 0;
}

int main(){
    string s,t;cin>>s>>t;n=s.size(),m=t.size();s=" "+s,t=" "+t;
    if(n<m) swap(s,t),swap(n,m);
    pw[0]=1;for(int i=1; i<=n; i++) pw[i]=pw[i-1]*base;
    for(int i=1; i<=n; i++){
        pres[i]=ls[s[i]-'a'],ls[s[i]-'a']=i;
        if(pres[i]) nxts[pres[i]]=i;
    }
    for(int i=1; i<=n; i++) if(!nxts[i]) nxts[i]=n+1;
    for(int i=1; i<=m; i++){
        pret[i]=lt[t[i]-'a'],lt[t[i]-'a']=i;
        if(pret[i]) nxtt[pret[i]]=i;
    }
    for(int i=1; i<=m; i++) if(!nxtt[i]) nxtt[i]=m+1;
    int l=1,r=m;
    while(l<r){
        int mid=(l+r+1)/2;
        if(check(mid)) l=mid;
        else r=mid-1;
    }
    cout<<l;
    return 0;
}
```

唔，因为这是 python 题，所以我用 AI 将以上代码转成了 python 代码，使用 Pypy3 语言即可通过。

```python
import sys
MOD = 10**18 + 3
BASE = 131

def build_pre_nxt(s):
    # s 已经是1下标
    size = len(s)-1
    pre = [ -1 ]*(size+5)
    nxt = [ size+1 ]*(size+5)
    last = [-1]*26
    for i in range(1, size+1):
        c = ord(s[i]) - ord('a')
        pre[i] = last[c]
        if last[c] != -1:
            nxt[last[c]] = i
        last[c] = i
    return pre, nxt

def get_pw(max_len):
    pw = [1]*(max_len+5)
    for i in range(1, max_len+5):
        pw[i] = (pw[i-1] * BASE) % MOD
    return pw

def main():
    data = sys.stdin.read().split()
    s_raw, t_raw = data[0], data[1]
    # 转1下标
    s = " " + s_raw
    t = " " + t_raw
    n = len(s)-1
    m = len(t)-1
    if n < m:
        s, t = t, s
        n, m = m, n

    max_need = max(n,m)
    pw = get_pw(max_need)

    pres, nxts = build_pre_nxt(s)
    pret, nxtt = build_pre_nxt(t)

    def check(x):
        mp = dict()
        # s
        ans = 0
        for i in range(1, x+1):
            if pres[i] != -1:
                val = ( (i - pres[i]) * pw[x - i] ) % MOD
                ans = (ans + val) % MOD
        mp[ans] = True

        l = 1
        r = x + 1
        while r <= n:
            pos = nxts[l]
            if pos <= r-1:
                sub = ((pos - l) * pw[(r-1)-pos]) % MOD
                ans = (ans - sub) % MOD
            ans = (ans * BASE) % MOD
            if pres[r] >= l+1:
                ans = (ans + (r - pres[r])) % MOD
            mp[ans] = True
            l += 1
            r += 1

        # t
        ans = 0
        for i in range(1, x+1):
            if pret[i] != -1:
                val = ((i - pret[i]) * pw[x - i]) % MOD
                ans = (ans + val) % MOD
        if ans in mp:
            return True

        l = 1
        r = x + 1
        while r <= m:
            pos = nxtt[l]
            if pos <= r-1:
                sub = ((pos - l) * pw[(r-1)-pos]) % MOD
                ans = (ans - sub) % MOD
            ans = (ans * BASE) % MOD
            if pret[r] >= l+1:
                ans = (ans + (r - pret[r])) % MOD
            if ans in mp:
                return True
            l += 1
            r += 1
        return False

    L = 1
    R = m
    while L < R:
        mid = (L + R + 1) // 2
        if check(mid):
            L = mid
        else:
            R = mid - 1
    print(L)

if __name__ == "__main__":
    main()
```
