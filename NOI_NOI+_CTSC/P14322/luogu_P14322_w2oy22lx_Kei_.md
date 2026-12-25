:::info[背景相关]
此图出自《蔚蓝档案》主线剧情“对策委员会篇”的第三章：梦之遗痕。

剧情中日奈为阻止星野破坏列车炮，当代最强与历史最强展开了激战，由于星野先前进行了多场高消耗的战斗，在列车上的最终战斗落败，与日奈一同坠入悬崖。

此时两人皆是重伤，而星野已经失去了战斗力。日奈向星野讲述列车炮的缘由，并说明这不是她一个人的责任。而由于星野承受不了失去栀子梦的痛苦加上地下室人在“混沌领域”的干预，她的神秘被反转为恐怖，也就是“荷鲁斯”。被恐怖支配的她爆发出强大的力量，在一周目中，日奈被星野击杀，也就是本题背景的图片。而在二周目中日奈只是被重创，后来在对策委员会众人和老师的帮助下，星野重新获救，列车炮也得到了妥善的处置，故事到此结束。
:::

### 思路
一个简单的转化：不难发现 $b_i \equiv x  \pmod a_i$ 等价于 $b_i-x \equiv 0 \pmod a_i$，即：$a_i \mid (b_i - x)$。

于是初始我们令 $b_i\gets |b_i - x|$。

考虑扫描线，从右往左扫，当左端点 $L$ 固定后，我们可以得到序列 $p_i=\displaystyle\max_{L\le j\le i} a_i$，由于 $p_i$ 是单调不降的，我们可以得到若干个 $p_i$ 相同的段 $[l,r]$，而且不难得出 $p_l=a_l$。这些段可以用单调栈来维护。

进一步地，我们可以维护每一个段 $[l,r]$ 对答案的贡献，也就是要求 $\displaystyle\sum_{i=l}^r [a_l\mid b_i]$。

设 $S(l,r,x)=\displaystyle\sum_{i=l}^r [x\mid b_i]$，先考虑在已知 $S$ 的情况下怎么计算每次询问的答案。

对于完全包含在询问区间 $[L,R]$ 内的段，我们可以直接对其求和，这不难用 BIT 维护。那么对于不完全包含在 $[L,R]$ 的段 $[l,r]$，必然满足 $L\le l\le R < r$，此时我们往答案里加上 $S(l,R,a_l)$ 即可。因此我们还需要快速求出每个点所在段的左端点，这个可以用序列并查集维护，注意序列并查集仅支持路径压缩，不能启发式合并或按秩合并。

我们考虑如何求 $S(l,r,x)$，不难发现其具有可减性，于是差分一下，就是 $S(1,r,x)-S(1,l-1,x)$。由于我们并不要求强制在线地求出 $S(l,r,x)$，因此可以先跑一遍扫描线求出需要计算的 $S(1,i,x)$，然后再离线求出 $S(1,i,x)$ 的值，处理完后再跑一遍扫描线即可。

那么现在就是要快速求出 $S(1,i,x)$。我们预处理每个数的因数，由于值域与 $n$ 同阶，因此可以类似埃氏筛枚举每个因数，再枚举每个因数的倍数，这样预处理的复杂度就为 $O(n\log n)$，证明就是调和级数。

求解方法依旧是扫描线，从左往右枚举每个 $b_i$，用桶统计每个因数的出现次数即可，注意特判 $b_i=0$。复杂度为 $O(n\tau(n))$ 其中 $\tau(n)$ 表示因数个数，在 $10^6$ 的值域下 $\tau(n)$ 最大为 $240$。

$n,m$ 同阶，处理询问的扫描线的时间复杂度为 $O(n\log n)$，总复杂度为 $O(n\log n+n\tau(n))$。

### 卡常
这道题既卡常数又卡空间，有一股 Ynoi 的味道。

卡空间的话一般是扫描线写法的问题，主流的两个写法就是 vector 和排序，由于 vector 是二维结构且需要动态开点，因此空间开支比较大，如果使用 vector 处理扫描线的话很容易被卡空间。

于是我们要写排序，把询问区间存下来，按端点排序，然后跑双指针。其他空间压缩技巧就是数组复用、无用数组释放、单调栈用动态开点等等。不过这都是笔者实现过程中尝试的技巧，最终实现中可能并未包含。

最后我们还需要处理一个比较头疼的问题，就是预处理每个数的因数。虽然预处理复杂度是 $O(n\log n)$，但同样需要动态扩容，直接 vector 存会被卡常，因为其动态扩容的复杂度太高了。

那咋办？可以用 basic_string 代替 vector，这玩意的功能与 vector 相似，而且跑得比 vector 快，因为它有 SSO 优化和更加优秀的内联。

当然也可以用链式前向星代替。

### 参考实现

```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
//#define int long long 
#define in(a) a = read()
#define PII pair<int , int>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5 , mod = 998244353;
const int inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f; 
inline int read() {
    int x = 0;
    char ch = getchar();
    bool f = 0;
    while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();
    while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
    return f ? -x : x;
}
struct node{
    int i , x , id;
}Q[N] , Q2[N << 1];
bool cmp(node x , node y) {
    return x.i < y.i;
}
int n , m , x , a[N] , b[N] , BIT[N] , fa[N] , t[N] , S[N << 1] , sta[N] , top , tot;
bool us[N] , vis[N];
basic_string<int>d[N];
inline int find(int u) {
    return fa[u] == u ? u : fa[u] = find(fa[u]);
}
inline void add(int i , int v) {
    for(; i <= n ; i += i & -i) BIT[i] += v;
}
inline int sum(int i) {
    int h = 0;
    for(; i ; i -= i & -i) h += BIT[i];
    return h;
}
signed main() {
    //cin_fast;
    in(n) , in(m) , in(x);
    for(int i = 1 ; i <= n ; i ++) in(a[i]);
    for(int i = 1 ; i <= n ; i ++) in(b[i]) , b[i] = abs(b[i] - x); // 第一步转化
    for(int i = 1 ; i <= n ; i ++) us[a[i]] = 1 , vis[b[i]] = 1;
    for(int i = 1 ; i <= m ; i ++) in(fa[i]);
    for(int i = 1 , r ; i <= m ; i ++) {
        in(r) , Q[i] = {fa[i] , r , i};
    }
    sort(Q + 1 , Q + m + 1 , cmp);
    for(int i = 1 ; i <= 1e6 ; i ++) { // 预处理因数
        if(!us[i]) continue;
        for(int j = i ; j <= 1e6 ; j += i) {
            if(vis[j]) d[j].push_back(i);
        }
    }
    for(int i = 1 ; i <= n ; i ++) fa[i] = i;
    for(int i = n , r , j = m ; i && j ; i --) { // 第一轮扫描线：求 S(1,r) 的位置
        while(top && a[sta[top]] <= a[i]) fa[sta[top]] = i , top --;
        if(top) r = sta[top] - 1;
        else r = n;
        sta[++ top] = i , Q2[++ tot] = {r , a[i] , i + m};
        while(j && Q[j].i == i) {
            int l = find(Q[j].x);
            Q2[++ tot] = {Q[j].x , a[l] , Q[j].id};
            j --;
        }
    }
    sort(Q2 + 1 , Q2 + tot + 1 , cmp);
    for(int i = 1 , j = 1 ; i <= n ; i ++) { // 第二轮扫描线：计算 S(1,r)
        if(!b[i]) t[0] ++;
        else for(auto v : d[b[i]]) t[v] ++;    
        while(j <= tot && Q2[j].i == i) {
            S[Q2[j].id] += t[Q2[j].x] + t[0] , j ++;
        }
    }
    tot = top = 0;
    for(int i = 1 ; i <= n ; i ++) fa[i] = i;
    for(int i = n , j = m ; i && j ; i --) { // 第三轮扫描线：求 S(1,l-1) 的位置
        while(top && a[sta[top]] <= a[i]) fa[sta[top]] = i , top --;
        sta[++ top] = i;
        if(i > 1) Q2[++ tot] = {i - 1 , a[i] , i + m};
        while(j && Q[j].i == i) {
            int l = find(Q[j].x);
            if(l > 1) Q2[++ tot] = {l - 1 , a[l] , Q[j].id};
            j --;
        }
    }
    sort(Q2 + 1 , Q2 + tot + 1 , cmp);
    memset(t , 0 , sizeof(t));
    for(int i = 1 , j = 1 ; i <= n ; i ++) { // 第四轮扫描线：计算 S(1,l-1)
        if(!b[i]) t[0] ++;
        else for(auto v : d[b[i]]) t[v] ++;    
        while(j <= tot && Q2[j].i == i) {
            S[Q2[j].id] -= t[Q2[j].x] + t[0] , j ++;
        }
    }
    top = 0;
    for(int i = 1 ; i <= n ; i ++) fa[i] = i;
    for(int i = n , j = m ; i && j ; i --) { // 第五轮扫描线：处理询问
        while(top && a[sta[top]] <= a[i]) {
            add(sta[top] , -S[sta[top] + m]);
            fa[sta[top]] = i , top --;
        }
        sta[++ top] = i , add(i , S[i + m]);
        while(j && Q[j].i == i) {
            int l = find(Q[j].x);
            b[Q[j].id] = sum(l - 1) + S[Q[j].id];
            j --;
        }
    }
    for(int i = 1 ; i <= m ; i ++) printf("%d " , b[i]);
    return 0;
}
/*
沉积在心口的悲伤
在温暖中渐渐深藏
就算在黑暗中迷茫
总有灯火在我身旁 
————《手心里的明天》
*/
```
