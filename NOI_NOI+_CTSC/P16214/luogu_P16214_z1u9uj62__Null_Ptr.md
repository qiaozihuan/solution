给定一个长度为 $n$ 的数组 $a$，每次修改其中一个元素的值。每次修改后，我们可以将当前数组重排，求每次修改后最小的 $B$，其中

$$
B = \sum_{i < j,\, |i - j| > 1} |a_i' - a_j'|.
$$

因为 $\sum n, \sum m \le 3 \times 10^5$，暴力不可行，考虑构造。

由瞪眼可得：将数组从小到大排序得到 $c_1 \le c_2 \le \dots \le c_n$，令 $k = \lfloor n/2 \rfloor$。则最优排列方式为：前半部分 $L = \{c_1,\dots,c_k\}$ 与后半部分 $R = \{c_{k+1},\dots,c_n\}$ 交错放置。

怎么瞪出来的呢，因为我们要最小化不相邻元素对的绝对差之和，所以应让数值相近的元素（同属 $L$ 或同属 $R$）占据下标奇偶性相同的位置，使它们参与求和，因为它们的差值较小。而数值相差较大的元素（$L$ 与 $R$ 之间）则占据相邻或奇偶性不同的位置，从而被排除在计算之外。交错排列恰好实现了这一点，将奇数位全部放 $L$，偶数位全部放 $R$，当然反过来也可以。

---

当然仅仅只有构造也明显无法通过，每次暴力计算 $B$ 依然会超时。数据范围提示需要 $\mathcal O(\log n)$ 级别的维护，因此考虑推公式并用数据结构维护。

因为在交错排列下，不相邻元素对恰好对应于下标奇偶性相同的元素对，因为相邻元素奇偶性不同，而间隔大于 $1$ 的偶数步长才会保持奇偶性一致。于是可以把 $B$ 化为：

$$
B = \sum_{\substack{1 \le i < j \le n \\ j - i \equiv 0 \pmod 2}} |a_i' - a_j'|.
$$

又因为排列是已经确定的，那么可以用排序后的数组 $c$ 表示该和。

对于排序后的序列 $c$ 定义：

$$
B_{\text{base}} = \sum_{\substack{1 \le i < j \le n \\ j-i \equiv 0 \pmod 2}} (c_j - c_i),
$$

当然了这个式子太复杂了，我们可以对其进行化简：

- 当 $c_t$ 作为被减数（即 $i=t$）时，与之配对的 $j$ 必须与 $t$ 同奇偶且 $j>t$，这样的 $j$ 有 $\displaystyle \left\lfloor \frac{n-t}{2} \right\rfloor$ 个，因此 $c_t$ 被加上的次数为 $\left\lfloor \frac{n-t}{2} \right\rfloor$。
- 当 $c_t$ 作为减数（即 $j=t$）时，与之配对的 $i$ 必须与 $t$ 同奇偶且 $i<t$，这样的 $i$ 有 $\displaystyle \left\lfloor \frac{t-1}{2} \right\rfloor$ 个，因此 $c_t$ 被减去的次数为 $\left\lfloor \frac{t-1}{2} \right\rfloor$。

所以 $c_t$ 的系数为

$$
\left\lfloor \frac{n-t}{2} \right\rfloor - \left\lfloor \frac{t-1}{2} \right\rfloor
$$

可以分奇偶证明：

$$
\sum_{i=1}^n \left( \left\lfloor \frac{n-i}{2} \right\rfloor - \left\lfloor \frac{i-1}{2} \right\rfloor \right) c_i = 2\sum_{i=1}^n i c_i - (n+1)\sum_{i=1}^n c_i
$$

我们可以记 $S = \sum_{i=1}^n c_i$，$W = \sum_{i=1}^n i c_i$，那么 $B_{\text{base}} = 2W - (n+1)S$。

---

然而 $B_{\text{base}}$ 是假设排列恰好为排序后的序列 $c_1, c_2, \dots, c_n$ 时同奇偶对的差值和。实际排列是交错的，因此同奇偶下标的集合发生了变化，需要引入修正项 $M$，使得

$$
B = B_{\text{base}} - M.
$$

下面按 $n$ 的奇偶性分别给出 $M$ 的表达式。

#### $n$ 为偶数，设 $n = 2k$

一个标准的交错排列长成这样：

| 下标 | 1 | 2 | 3 | 4 | … | 2k-1 | 2k |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 元素 | $c_1$ | $c_{k+1}$ | $c_2$ | $c_{k+2}$ | … | $c_k$ | $c_{2k}$ |

- 奇数下标集合对应 $L = \{c_1,\dots,c_k\}$，其和记为 $S_L$。
- 偶数下标集合对应 $R = \{c_{k+1},\dots,c_{2k}\}$，其和记为 $S_R$。

在 $B_{\text{base}}$ 中，相邻奇偶下标对之间的差值被计入了求和，而交错排列中这些对被排除了，因此需要减去这一部分，同时，分组方式也带来了额外的差异。修正项为

$$
M = 2(S_R - S_L) - (c_{k+1} - c_k).
$$

#### $n$ 为奇数，设 $n = 2k + 1$

此时中位数 $c_{k+1}$ 可归入小数群（放在奇数位末尾）或归入大数群（放在偶数位开头），两种归法对应两个修正量，取较大者可使最终 $B$ 最小。

- 归入小数群：奇数位集合为 $\{c_1,\dots,c_k,c_{k+1}\}$，和为 $S_L' = S_L + c_{k+1}$；偶数位集合为 $\{c_{k+2},\dots,c_{2k+1}\}$，和为 $S_R$。修正项为

  $$
  M_1 = 2S_R - 2S_L' + c_{k+1} - c_{k+2}.
  $$

- 归入大数群：奇数位集合为 $\{c_1,\dots,c_{k-1},c_k\}$，和为 $S_L'' = S_L - c_k$；偶数位集合为 $\{c_{k+1},c_{k+2},\dots,c_{2k+1}\}$，和为 $S_R + c_{k+1}$。修正项为

  $$
  M_2 = 2S_R - 2S_L'' - c_k - c_{k+1}.
  $$

取 $M = \max(M_1, M_2)$。

---

综上所述，只需维护：

- 全体元素和 $S$，
- 按值排序后的位置加权和 $W = \sum i \cdot c_i$，
- 前 $k$ 小元素的和（及前 $k-1$ 小和），
- 第 $k, k+1, k+2$ 小的元素值。

很明显，这些都可以用平衡树在 $O(\log n)$ 时间内完成单次修改与查询。具体实现见代码。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define endl "\n"
using namespace std;

const int MAXN=1e6+5;
mt19937 rd(114514);
int root,T1,T2,T3,idx,opt,x;
struct FHQ{
	int lc,rc,key,val,sz,sum,wsum;
}fhq[MAXN];
int build(int v){
	fhq[++idx]={0,0,(int)rd(),v,1,v,v};
	return idx;
}
void push_up(int v){
	fhq[v].sz=fhq[fhq[v].lc].sz+fhq[fhq[v].rc].sz+1;
	fhq[v].sum=fhq[fhq[v].lc].sum+fhq[fhq[v].rc].sum+fhq[v].val;
    fhq[v].wsum=fhq[fhq[v].lc].wsum + (fhq[fhq[v].lc].sz+1)*fhq[v].val+fhq[fhq[v].rc].wsum+(fhq[fhq[v].lc].sz+1)*fhq[fhq[v].rc].sum;
}

void split(int u,int v,int &x,int &y){
	if (!u){x=y=0;return;}
	if (fhq[u].val>v) {y=u;split(fhq[u].lc,v,x,fhq[u].lc);}
	else {x=u;split(fhq[u].rc,v,fhq[u].rc,y);}
	push_up(u);
}
int merge(int x,int y){
	if (!x||!y) return x+y;
	if (fhq[x].key<fhq[y].key){
		fhq[x].rc=merge(fhq[x].rc,y);
		push_up(x);return x;
	}else{
		fhq[y].lc=merge(x,fhq[y].lc);
		push_up(y);return y;
	} 
}
void insert(int v){
	split(root,v,T1,T2);
	root=merge(merge(T1,build(v)),T2);}
void erase(int v){
	split(root,v,T1,T2);split(T1,v-1,T1,T3);
	T3=merge(fhq[T3].lc,fhq[T3].rc);
	root=merge(merge(T1,T3),T2);
}
int find_rank(int v){
	split(root,v-1,T1,T2);
	int res=fhq[T1].sz+1;
	root=merge(T1,T2);return res;
}
int kth(int k){
	if (k<=0||k>fhq[root].sz) return 0; 
	int u=root;
	while (u){
		int tmp=fhq[fhq[u].lc].sz+1;
		if (tmp==k) break;
		else if (tmp>k) u=fhq[u].lc;
		else {k-=tmp;u=fhq[u].rc;}
	}
	return fhq[u].val;
}
int find_pre(int v){
	split(root,v-1,T1,T2);
	int u=T1;
	while (fhq[u].rc) u=fhq[u].rc;
	root=merge(T1,T2);
	return fhq[u].val;
}
int find_next(int v){
	split(root,v,T1,T2);
	int u=T2;while (fhq[u].lc) u=fhq[u].lc;
	root=merge(T1,T2);return fhq[u].val;
}
int query(int u, int k) {
    if (!u||k<=0) return 0;
    int lsz=fhq[fhq[u].lc].sz;
    if (k<=lsz) return query(fhq[u].lc,k);
    else if (k==lsz+1)return fhq[fhq[u].lc].sum+fhq[u].val;
    else return fhq[fhq[u].lc].sum + fhq[u].val+query(fhq[u].rc,k-lsz-1);
}
int a[300005];
void work(){
	root=idx=0;
	int sum=0;
	int n,m;
	cin>>n>>m;
	for (int i=1;i<=n;i++){
		cin>>a[i];
		insert(a[i]);
		sum+=a[i];
	}
	int id,delt;
	while (m--) {
        cin>>id>>delt;
        int lst=a[id];
        erase(lst);sum-=lst;
        a[id]=lst+delt;
        insert(lst+delt);
        sum+=lst+delt;
        int wsum=fhq[root].wsum,abss=2*wsum-(n+1)*sum;
        int maxx=0,k=n/2;
        if (n%2==0) {
            int suma=query(root,k),sumb=sum-suma;
            maxx=2*(sumb-suma)-(kth(k+1)-kth(k));
        } else {
        	int hou = sum - query(root,k+1),qian=query(root,k),qianz=query(root, k-1);
			int t1=2*hou-2*qian+kth(k+1)-kth(k+2);
			int t2=0;
			t2=2*hou-2*qianz-kth(k)-kth(k+1);
			maxx=max(t1,t2);
        }
        cout<<abss-maxx<<endl;
    }
}
main(){
	ios::sync_with_stdio(0);
	int T;cin>>T;
	while (T--) work();
}
```
