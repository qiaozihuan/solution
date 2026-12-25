以下称博为 $0$，奕为 $1$。

遇到这种区间维护一个不知道啥信息的题，我们肯定先分析信息的性质。

思考如何简单地求出一个博弈的胜负情况。容易发现，一个博弈状态是 $0$ 胜利当前仅当 $\forall b_i = 1,a_i \in S_{[i + 1,r]}$。$S_{[i + 1,r]}$ 表示 ${[i + 1,r]}$ 中 $b_j = 0$ 的 $a_j$ 构成的线性基。因为对于每个 $1$ 的数字，如果它被后面的线性基包含了，我们可以在后面取反一些数的决策，使得这个 $1$ 的数字被包含。

然后我们分析一下这个信息的单调性。不难看出，如果我们令 $lp_i = x$ 为最小的 $x$ 使得 $\forall b_j = 1,j \in [x,i],a_j \in S_{[j + 1,i]}$（即 $i$ 为右端点，使得 $0$ 获胜的最大区间的左端点），这个 $x$ 左边的都是 $1$ 获胜，右边的都是 $0$ 获胜。

这个 $lp$ 的求法我只想到了线段树维护线性基上二分，但是题解给了一个很巧妙的做法：我们维护一个栈，从右往左扫，假设扫到了 $i$，则栈里的每个数表示 $lp \le i +1$ 的所有位置。同时维护栈里每两个数之间的线性基，加入一个 $i$ 就从左往右合并，直到 $i$ 被栈顶线性基包含。

这个合并的复杂度是一个 $\log$ 的。考虑一个数 $x$ 的插入历程，初始时，$x$ 有 $\log_2 x$ 位，每次失败操作`x ^= p[i]`都会消去当前最高位，使位数减少。一个数最多只能经历 $\log_2 x$ 次失败操作，因为之后就变为  $0$ 了。

这真是太牛了。后面答案的计算我们扫描线 + 树状数组/线段树弄一下就行了。复杂度 $O(n \log V + (n+q) \log n)$。

```
#include <bits/stdc++.h>
#define int long long
#define ul unsigned long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;

const int N = 5e5 + 10,mod = (1ll << 32);

int b[N],n,m;
int st[N],tp,lp[N];
ul a[N];

ul Sd,Cnt,TP;
ul Rd(){Sd^=Sd<<19,Sd^=Sd>>12,Sd^=Sd<<29;return Sd^=++Cnt;}
void GetA(ul &a){a=Rd()%((1ull<<60)-2)+1;}
void GetLR(int &l,int &r){
    l=Rd()%n+1,r=Rd()%n+1;
    if(l>r)swap(l,r);
}

struct Query{
    int l,r,ord;
}q[N * 3];

struct Base{
    int p[62];

    Base(){memset(p,0,sizeof(p));}
    void clear(){memset(p,0,sizeof(p));}
    void ins(int x){
        for(int i = 60;i >= 0;i --){
            if(x & (1ll << i)){
                if(p[i]) x ^= p[i];
                else{p[i] = x;return;}
            }
        }
    }

    bool check(int x){
        for(int i = 60;i >= 0;i --){
            if(x & (1ll << i)) x ^= p[i];
        }return (x == 0);
    }
}base[N];

void merges(Base &b1,Base b2){
    for(int i = 60;i >= 0;i --){
        if(b2.p[i]) b1.ins(b2.p[i]);
    }
}

struct BIT{
    int t[N];
    int query(int x){int ans = 0;for(;x;x -= x & (-x)) ans += t[x];return ans;}
    void add(int x,int y){for(;x <= n; x += x & (-x))t[x] += y;}
}bit1,bit2;

unsigned ans[N * 3];

int calc(int x){
    return bit1.query(x) + (bit2.query(n) - bit2.query(x)) * x;
}

signed main(){
    ios::sync_with_stdio(0); 
    cin.tie(0);

    cin >> n >> m >> TP;
    string s;cin >> s;
    for(int i = 1;i <= n;i ++) b[i] = s[i - 1] - '0';
    for(int i = 1;i <= m;i ++) q[i].ord = i;
    if(TP == 0){
        for(int i = 1;i <= n;i ++) cin >> a[i];
        for(int i = 1;i <= m;i ++) cin >> q[i].l >> q[i].r;
    }else{
        Sd = TP,Cnt = 0;
        for(int i = 1;i <= n;i ++) GetA(a[i]);
        for(int i = 1;i <= m;i ++) GetLR(q[i].l,q[i].r);

    }
    for(int i = 1;i <= n;i ++) lp[i] = 1;
    for(int i = 1;i <= n;i ++) if(b[i]) lp[i] = i + 1;
    for(int i = n;i >= 1;i --){
        if(b[i] == 0){
            st[++tp] = i;
            base[tp].clear();base[tp].ins(a[i]);
        }else{
            while(tp && !base[tp].check(a[i])){
                if(tp > 1) merges(base[tp - 1],base[tp]);
                lp[st[tp]] = i + 1;
                tp --;
            }
        }
    }

    sort(q + 1,q + m + 1,[](Query q1,Query q2){
        return q1.r < q2.r;
    });

    for(int r = 1,j = 1;r <= n;r ++){
        if(lp[r] > 1) bit1.add(lp[r] - 1,lp[r] - 1),bit2.add(lp[r] - 1,1);
        while(j <= m && q[j].r == r){
            ans[q[j].ord] = calc(q[j].r) - calc(q[j].l - 1);
            j ++;
        }
    }

    unsigned sum = 0;
    for(int i = 1;i <= m;i ++){

        if(TP) sum ^= (ans[i] * i);
        else cout << ans[i] << '\n';
    }
    if(TP) cout << sum << '\n';
    
    
    return 0;
}
```
