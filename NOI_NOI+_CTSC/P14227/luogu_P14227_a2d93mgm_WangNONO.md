小构造好玩爱玩，首先考虑这个询问可以用来干什么，问很多数字好像没有用，所以我们一次询问只问两个数组成的排列。

于是我们发现当进行 $xxxxx....xxxyyyyyyy....yyyy$ 形式的询问时，我们好像可以大致的分出 $x$ 和 $y$ 在哪一边。

具体地，设询问的返回值为 $r$，则

- $r=0$ 时，说明 $x$ 和 $y$ 位置都不对，所以显然 $x$ 在右边，$y$ 在左边。
- $r=2$ 时，说明 $x$ 和 $y$ 位置都对，$x$ 在左边，$y$ 在右边。
- $r=1$ 时，这种情况最特殊，我们只能确定 $x$ 和 $y$ 在同一边，怎么办？这时候我们就需要通过询问出他们中的某一个来推断二者的位置了。

通过以上分析，我们显然可以直接分治，对于一个区间 $[l,r]$，定义 $mid=\lfloor\frac{l+r}{2}\rfloor$，我们的目标就是区分出该区间内每一个数是在 $[l,mid]$ 还是 $[mid+1,r]$。

怎么做呢？定义一个 $i$ 从 $l$ 开始，每次先询问两个数 $i$ 和 $i+1$，分两类：

- 如果询问的结果不为 $1$，依据上面的方法，我们可以确定这两个数的位置，$i\to i+2$。
- 如果询问结果为 $1$，我们可以先保留，并将 $i\to i+1$，此时我们只需要后面的询问有一个不是 $1$ 的就可以知道这两个数的位置了。

最后如果还剩了一些位置没有确定，那说明这些位置一定都是后缀的询问为 $1$ 的那些，所以都在同一边，看一下左右两边哪边没满全放进去就行了。

这样就做完了，但是有一个问题，这么做的询问次数似乎可以被卡掉。

完了难道要卡到最后一步了吗？此时注意到这个序列如果说不故意卡的话，显然是不可能卡掉的，那么我们直接一波打乱序列，次数不就对了，当然这道题数据有点水所以你不打乱也是能过的。

:::success[Code]
```cpp
// By wnn
#include<bits/stdc++.h>
//#include<ext/pb_ds/assoc_container.hpp>
//#include<ext/pb_ds/priority_queue.hpp>
//#include<ext/pb_ds/exception.hpp>
//#include<ext/pb_ds/hash_policy.hpp>
//#include<ext/pb_ds/list_update_policy.hpp>
//#include<ext/pb_ds/tree_policy.hpp>
//#include<ext/pb_ds/trie_policy.hpp>
//using namespace __gnu_pbds;
using namespace std;

#define int long long
namespace OI{
    namespace Simple_name{
        #define myfreopen freopen(".in", "r", stdin),freopen(".out", "w", stdout)
        using ll = long long;
        using db = double;
        using ull = unsigned long long;
        using pdd = pair<db, db>;
        using pii = pair<int, int>;
        using pll = pair<ll, ll>;
        #define pq priority_queue
        #define rep(i,a,b) for(int i=(a),i##_end=(b);i<=i##_end;++i)
        #define dep(i,a,b) for(int i=(a),i##_end=(b);i>=i##_end;--i)
        #define x1 x_1
        #define y1 y_1
        #define fir first
        #define sec second
        #define pb push_back
        #define I_love_you ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    }
    using namespace Simple_name;
    namespace Val{
        #define eps 1e-9
        #define inf32 0x3f3f3f3f
        #define inf64 0x3f3f3f3f3f3f3f3fll
        #define mod1 (int)(1e9 + 7)
        #define mod2 998244353
        #define PI acos(-1.0)
        #define db_e (double)(2.71828182845904523536028)
    }
    using namespace Val;
    namespace Function{
        #define ls(x) (x << 1)
        #define rs(x) ((x << 1) | 1)
        #define mid(l, r) ((l + r) >> 1)
        #define debug(x) cerr<<#x<<"="<<x<<endl
        #define log(x, y) (log2(y) / log2(x)) // 以x为底y的对数
        #define WA cerr << "Wrong Answer" << endl
        #define init_inf32(x) memset(x, 0x3f, sizeof(x))
        #define init_inf64(x) memset(x, 0x3fll, sizeof(x))
        #define init_0(x) memset(x, 0, sizeof(x))
        #define Dec(x) fixed << setprecision(x)
        ll pw(ll x, ll P, ll mod = mod1){
            ll ret = 1;
            while(P){
                if(P & 1) ret = ret * x % mod;
                x = x * x % mod; P >>= 1;
            }
            return ret;
        }
    }
    using namespace Function;
}
using namespace OI;
// Init rnd()
mt19937 rnd(time(0) ^ clock());
// Constants
const int dx[4] = {1, -1, 0, 0};
const int dy[4] = {0, 0, 1, -1};
const int N = 5e5 + 5;
#define V vector<int>

int Ask(V vc){
    cout << "0 "; for(const int &x : vc) cout << x << " ";
    cout << endl; int x; cin >> x; return x;
}
void Guess(V vc){
    cout << "1 "; for(const int &x : vc) cout << x << " ";
    cout << endl; exit(0);
}
int n; V vc;
// 11111....1112222....2222
V gz(int x, int y, int mid){ V ret;
    rep(i, 1, mid) ret.pb(x);
    rep(i, mid + 1, n) ret.pb(y);
    return ret;
} V res;
void Solve(int l, int r, V node){
    if(l == r) return void(res[l - 1] = node[0]);
    int mid = mid(l, r);
    shuffle(node.begin(), node.end(), rnd);
    int pos = 0; vector<int> L, R;
    int len = node.size(); rep(i, 0, len - 2){
        int ret = Ask(gz(node[i], node[i + 1], mid));
        if(ret == 0){ // 右 左
            while(pos <= i) R.pb(node[pos++]);
            L.pb(node[++i]); pos = i + 1;
        }else if(ret == 2){ // 左 右
            while(pos <= i) L.pb(node[pos++]);
            R.pb(node[++i]); pos = i + 1;
        } // ret == 1 两者相同，无法确定，交给后面裁定，并且只往后一个
        // cerr << i << "\n";
    }
    if(((int)L.size() ^ (mid - l + 1))){while(pos < len) L.pb(node[pos++]);}
    else{while(pos < len) R.pb(node[pos++]);}
    Solve(l, mid, L); Solve(mid + 1, r, R);
}
void init(){
    cin >> n; res.resize(n); vector<int> tmp; rep(i, 1, n) tmp.pb(i);
    if(n == 1) return void(cout << 1 << " " << 1 << endl);
    Solve(1, n, tmp); Guess(res);
}
void solve(){

}

signed main(){
//	myfreopen;
    I_love_you;
    init();
    int T = 1;
//	cin >> T;
    while(T--){
        solve();
    }
    return 0;
}
/*things to check:
* Will it MLE?
* Is array big enough?
* Do you need long long?
* Is inf big enough?
* max or min?
* Yes,No or YES,NO?
* Is there anything extra to output?
* Did you Countershoot?
* Have you measured the limit data?
* More measurements should be cleared!!!
*/ 
```
:::
