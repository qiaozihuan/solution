分讨细节题，一坨。

### 思路：

显然有一个显然的无解情况 $p_n = 1$，此时怎么操作都换不了 $1$ 的位置，我们可以证明其它情况均有解。

你发现最后限制是 $\le n$ 或者 $\le n + 1$ 的，于是可以想到大概每次操作至少都要复原一个位置？

什么情况下每次可以交换任意两个位置呢？肯定是拿极大值考虑，假设现在 $p_1 = 1$，那么操作 $(1, i, j)$ 的作用是交换 $p_i, p_j$，于是只要我们能使得 $p_1 = 1$，那么久可以在最多 $n - 2$ 次操作内复原。

所以问题转化为用 $2 \sim 3$ 次操作把 $1$ 复原到 $p_1$ 位置上，先找 $pos$ 满足 $p_{pos} = 1$。

考虑选择 $(i, j, k)$ 时 $p_i > p_k$ 会交换 $p_i, p_j$，于是想到选择 $(1, pos, k)$，但是 $p_k$ 可能是比 $p_1$ 大的那怎么办？考虑找到 $pos$ 左右分别的最大值最小值，那么如果 $Lmx > Rmn$ 大的，于是可以把 $Lmxid$ 换到 $1$（操作 $(1, Lmxid, pos)$），此时操作 $(1, pos, Rmnid)$ 一定满足 $p_1 > p_{Rmnid}$ 了，于是可以在两次操作内将 $1$ 复原。

否则 $Lmx < Rmn$ 的时候，这说明 $pos$ 左边元素全部小于右边元素了，场上一堆同学认为这无解直接炸了；实际上是有解的，策略还是使得找到 $p_1 > p_k$，具体的，操作 $(1, Lmnid, Rmxid)$ 效果是交换 $p_{Lmnid}, p_{Rmxid}$，然后直接操作 $(1, pos, Rmxid)$ 即可（显然 $p_1 > Lmn$）于是就将 $1$ 复原了，也只要两次操作。

但是你发现上面情况在 $p_1 = Lmn$ 的时候是有问题的，策略是换一个左边最小值过去使得 $p_1$ 大于这个，但是当 $p_1$ 本身就是最小值时是失效的，此时考虑把最小值换走，即直接操作 $(1, 2, pos)$，显然会会交换 $p_1, p_2$，此时 $p_2$ 就是最小值了，再进行上面操作就可以三次复原 $1$。

但是这样还是有问题，当 $pos = 2$ 的时候 $(1, 2, pos)$ 操作会失效，此时考虑把 $1$ 换到后面去，操作 $(1, 2, 3)$ 会把 $p_2, p_3$ 交换使得 $p_3 = 1$，但是此时仍然可能是 $Lmx < Rmn$ 使得按照上面要最多三次才能复原，这样就四次了！那咋办？

于是考虑把 $p_2$ 和后面最大的位置交换就行了，操作 $(1, 2, Rmx)$ 交换 $p_2, p_{Rmxid}$，此时 $Lmx'$ 一定比 $Rmn'$ 大；但是这样还有一个问题，如果 $Rmxid = n$ 即 $p_n = n$ 的话，这样换会把 $p_n' = 1$ 无解，这是不行的，此时你发现 $p_n = n$ 是已经复原了，所以后面我们可以少复原一次，于是这里可以多一次复原 $1$ 的操作，操作 $(1, 2, 3)$ 即可。

上面结论在 $n \le 3$ 时可能有小细节问题，需要暴力特判；时间复杂度为 $O(n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first

#define se second

#define lowbit(x) ((x) & (-(x)))

using namespace std;
typedef long long ll;
const int N = 2e6 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
    if(x < 0){
        putchar('-');
        x = -x;
    } 
    if(x > 9)
      write(x / 10);
    putchar(x % 10 + '0');
}
int T, n, lim;
int p[N], w[N];
vector<array<int, 3>> ans;
inline void print(){
    if((int)ans.size() > lim){
        puts("-1");
        return ;
    }
    write(ans.size());
    putchar('\n');
    for(auto t : ans){
        for(auto v : t){
            write(v);
            putchar(' ');
        }
        putchar('\n');
    }
    for(int i = 1; i <= n; ++i){
        // cerr << p[i] << ' ';
        assert(p[i] == i);
    }
    // cerr << '\n';
}
inline void solve(){
    n = read(), lim = read();
    for(int i = 1; i <= n; ++i)
      p[i] = read(), w[i] = 0;
    ans.clear();
    if(n == 1){
        puts("0");
        return ;
    }
    if(n == 2){
        if(p[1] > p[2])
          puts("-1");
        else
          puts("0");
        return ;
    }
    if(n == 3){
        int cnt = 0;
        while(!(p[1] == 1 && p[2] == 2 && p[3] == 3) && cnt < lim){
            ++cnt;
            if(p[1] > p[3])
              swap(p[1], p[2]);
            else
              swap(p[2], p[3]);
        }
        if(p[1] == 1 && p[2] == 2 && p[3] == 3){
            write(cnt);
            putchar('\n');
            while(cnt--)
              puts("1 2 3");
        }
        else
          puts("-1");
        return ;
    }
    if(p[n] == 1){
        puts("-1");
        return ;
    }
    int pos1 = 0;
    for(int i = 1; i <= n; ++i){
        if(p[i] == 1){
            pos1 = i;
            break;
        }
    }
    if(pos1 != 1){
        if(pos1 == 2 && p[1] == 2){
            if(p[n] != n){
                int mx = 0, mxid = 0;
                for(int i = pos1 + 1; i <= n; ++i){
                    if(p[i] > mx){
                        mx = p[i];
                        mxid = i;
                    }
                } 
                ans.push_back({1, 2, mxid});
                swap(p[2], p[mxid]);
                pos1 = mxid;
                // cerr << p[2] << ' ' << p[pos1] << '\n';
            }
            else{
                ans.push_back({1, 2, 3});
                swap(p[2], p[3]);
                pos1 = 3;
            }
        }
        int mx = 0, mxid = 0, mn = n + 1, mnid = 0;
        for(int i = 1; i < pos1; ++i){
            if(p[i] > mx){
                mx = p[i];
                mxid = i;
            }
        }
        for(int i = pos1 + 1; i <= n; ++i){
            if(p[i] < mn){
                mn = p[i];
                mnid = i;
            }
        }
        // cerr << mx << ' ' << mn << '\n';
        // exit(0);
        if(mx > mn){
            if(mxid != 1){
                ans.push_back({1, mxid, pos1});
                swap(p[1], p[mxid]);
            }
            ans.push_back({1, pos1, mnid});
            swap(p[1], p[pos1]);
        }
        else{
            // cerr << "Yes\n";
            mx = mxid = 0, mn = n + 1, mnid = 0;
            for(int i = 1; i < pos1; ++i){
                if(p[i] < mn){
                    mn = p[i];
                    mnid = i;
                }
            }
            for(int i = pos1 + 1; i <= n; ++i){
                if(p[i] > mx){
                    mx = p[i];
                    mxid = i;
                }
            }
            if(mnid == 1){
                ans.push_back({1, 2, pos1});
                swap(p[1], p[2]);
                mnid = 2;
            }
            ans.push_back({1, mnid, mxid});
            swap(p[mnid], p[mxid]);                
            ans.push_back({1, pos1, mxid});
            swap(p[1], p[pos1]);
        }
    }
    if(p[1] == 1){
        for(int i = 1; i <= n; ++i)
          w[p[i]] = i;
        for(int i = n; i >= 2; --i){
            if(w[i] == i)
              continue;
            ans.push_back({1, min(w[i], i), max(w[i] ,i)});
            w[p[i]] = w[i];
            // cerr << w[i] << ' ' << i << '\n';
            swap(p[i], p[w[i]]);
            w[i] = i;
        }
        print();
    }
    else{
        puts("-1");
        return ;
    }
}
int main(){
    // freopen("koron.in", "r", stdin);
    // freopen("koron.out", "w", stdout);
    int T = read();
    while(T--)
      solve();
    return 0;
}
```
