在公开赛第一次见到这道题的时候我还是个刚学 OI 的萌新，现在不知不觉马上就要退役了，回想起学 OI 的三年也没有什么成绩，写篇题解纪念一下我还未开始便已结束的 OI 生涯。

根据题意，发现对后面的状态构成限制的只有当前确定的最后一个数，容易想到设 $dp_{i,j}$ 为使前 $i$ 个数不降且最后一个数为 $j$ 时花费的最小代价，依题意转移可以得到一个 $O(nV)$ 的 dp。

不难发现，每个数如果要往下修改，改成和上一个数相同一定不劣（因为再往下对后面的限制更多，但没有任何好处），而如果要往上修改，改成和后面某个数相同一定不劣（因为越往上代价越大，而如果改成了后面两个数之间的一个数，显然不会比往下调整到后面出现过的第一个数优），所以我们可以进行离散化做到 $O(n^2)$，拿到 40pts。

另外一个维度似乎没有什么好优化的了，考虑一次在 $O(\log n)$ 的时间内转移一行。观察状态转移方程，可以发现 $dp$ 数组的第 $i$ 行相对于 $i-1$ 行相当于依次进行了三步修改：

* 把每个元素变为以它为起点的后缀的最小值。
* 把 $j<a_i$ 的元素全部加上 $C$。
* 把 $j\ge a_i$ 的元素各自加上自己的代价，也就是 $j-a_i$，当然离散化了之后就是 $b_j-b_{a_i}$。这个可以等效为一次给下标为 $j$ 的元素加上 $b_j$ 和一次次区间减 $b_{a_i}$，前者打一个跟区间加类似的标记就行了。

可以发现后两个操作都是容易用线段树维护的，但是第一个操作似乎不太好维护。~~然后就在这里卡了很久。~~

观察到操作前原序列也是由这三步操作得来的，第一步会把数组变成单调不降的，而后两个操作也会保持数组分别在 $[1,a_i)$ 和 $[a_i,n]$ 中保持单调不降，这时原序列成为了由两个单调不降序列拼接起来的序列，如图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/ddh6d507.png)

现在考虑对原序列进行取后缀最小值操作，可以发现得到的序列是：

![](https://cdn.luogu.com.cn/upload/image_hosting/x93nfv88.png)

相当于只是对一个区间进行了区间赋值，赋值区间的起点是（从右往左）第一个后缀最小值比 $[a_i,n]$ 小的位置，终点是 $a_i-1$。需要在线段树上维护一个最小值，做第三个操作时由于操作区间内原序列不降 $b_i$ 也不降所以最小值肯定在操作区间最左端取到，修改最小值时加上 $b_l$ 即可。找区间的起点就在线段树上二分，可以在 $O(\log n)$ 的时间内完成，总复杂度 $O(n\log n)$，可以通过。

代码有点难写。另外有点卡常，要加个 `inline` 才能过。

```
#include <iostream>
#include <algorithm>
#define int long long
using namespace std;
int a[5000005], b[5000005], t[5000005], t2[5000005], ass[5000005], minn[5000005];
inline void pushdown(int l, int r, int n) {
if (l == r) {if (ass[n] != -1) minn[n] = ass[n]; minn[n] += t[n] + t2[n] * b[l]; return;}
int mid = (l + r) >> 1;
if (ass[n] != -1) {minn[n<<1] = ass[n<<1] = minn[n<<1|1] = ass[n<<1|1] = ass[n]; t[n<<1] = t[n<<1|1] = t2[n<<1] = t2[n<<1|1] = 0; ass[n] = -1;}
t[n<<1] += t[n]; t[n<<1|1] += t[n];
t2[n<<1] += t2[n]; t2[n<<1|1] += t2[n];
minn[n<<1] += t[n] + t2[n] * b[l]; minn[n<<1|1] += t[n] + t2[n] * b[mid+1];
t[n] = 0; t2[n] = 0;
}
void addd(int l, int r, int n, int x, int y, int v) {
pushdown(l, r, n);
if (l == x && r == y) {t[n] += v; minn[n] += v; return;}
int mid = (l + r) >> 1;
if (y <= mid) {addd(l, mid, n<<1, x, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]); return;}
if (x > mid) {addd(mid+1, r, n<<1|1, x, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]); return;}
addd(l, mid, n<<1, x, mid, v); addd(mid+1, r, n<<1|1, mid+1, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]);
}
void addd2(int l, int r, int n, int x, int y, int v) {
pushdown(l, r, n);
if (l == x && r == y) {t2[n] += v; minn[n] += b[l] * v; return;}
int mid = (l + r) >> 1;
if (y <= mid) {addd2(l, mid, n<<1, x, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]); return;}
if (x > mid) {addd2(mid+1, r, n<<1|1, x, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]); return;}
addd2(l, mid, n<<1, x, mid, v); addd2(mid+1, r, n<<1|1, mid+1, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]);
}
void assign(int l, int r, int n, int x, int y, int v) {
pushdown(l, r, n);
if (l == x && r == y) {ass[n] = v; minn[n] = v; t[n] = 0; t2[n] = 0; return;}
int mid = (l + r) >> 1;
if (y <= mid) {assign(l, mid, n<<1, x, y, v); return; minn[n] = min(minn[n<<1], minn[n<<1|1]);}
if (x > mid) {assign(mid+1, r, n<<1|1, x, y, v); return; minn[n] = min(minn[n<<1], minn[n<<1|1]);}
assign(l, mid, n<<1, x, mid, v); assign(mid+1, r, n<<1|1, mid+1, y, v); minn[n] = min(minn[n<<1], minn[n<<1|1]);
}
int query(int l, int r, int n, int x, int y) {
pushdown(l, r, n); if (l == x && r == y) return minn[n];
int mid = (l + r) >> 1;
if (y <= mid) return query(l, mid, n<<1, x, y);
if (x > mid) return query(mid+1, r, n<<1|1, x, y);
return min(query(l, mid, n<<1, x, mid), query(mid+1, r, n<<1|1, mid+1, y));
}
int query2(int l, int r, int n, int v, int minn) {
pushdown(l, r, n); 
if (l == r) return l;
int mid = (l + r) >> 1; int qwq = min(minn, query(l, r, n, mid+1, r));
if (qwq >= v) return query2(l, mid, n<<1, v, qwq);
return query2(mid+1, r, n<<1|1, v, minn);
}
signed main() {ios::sync_with_stdio(0); cin.tie(0);
int n, C; cin >> n >> C; for (int i=1; i<=n; i++) cin >> a[i], b[i] = a[i]; sort(b+1, b+1+n); for (int i=1; i<=n; i++) a[i] = lower_bound(b+1, b+1+n, a[i]) - b;
for (int i=1; i<=n; i++) {
if (a[i]-1) addd(1, n, 1, 1, a[i]-1, C);
addd2(1, n, 1, a[i], n, 1); addd(1, n, 1, a[i], n, -b[a[i]]);
int qaq = query(1, n, 1, a[i], n); int rzh = query2(1, n, 1, qaq, 0x3fffffffffffffffll); rzh += a[rzh] < qaq;
if (rzh <= a[i]-1) assign(1, n, 1, rzh, a[i]-1, qaq);
} cout << query(1, n, 1, 1, n) << endl;}
```
