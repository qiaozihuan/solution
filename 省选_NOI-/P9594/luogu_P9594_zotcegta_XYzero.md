首先，我们注意到影响我们选的是已经选的线段的最大 $r$ 和它们的颜色关系。

如果按照一般顺序转移，我们肯定得记录当前最大 $r$，因为它是可以变化的，所以我们不妨以右端点排序来解决这个问题，于是前面的 $r$ 肯定小于当前的 $r_i$，这样只需要考虑前面线段与当前线段左端点的相交关系即可。

我们设 $f_i$ 表示以第 $i$ 线段结尾的选择方案中权值和最大值，可以发现这样设状态同时包含了最大 $r$ 和颜色两个信息，朴素转移肯定是 $\mathcal O(m^2)$ 的，考虑优化。

我们可以想象到答案的最后形态肯定是若干连续段，然后每一个连续段内选权值和最大的一种颜色。

当我们已经选了 $i$ 这条线段时，我们考虑去枚举一个左端点 $L$ 并选取 $[L,i]$ 内所有颜色为 $c_i$ 的线段，也就是枚举连续段，当这样一个 $L$ 确定时，前面的线段肯定不能与这个连续段有交。

我们设 $g_i=\max_{0\le j\le i}f_j$，即前缀最大值。

$p_i=\max\{j\mid r_j<l_i\}$，即 $i$ 前面最大的与 $i$ 不交的线段。

确定一个 $L$，答案就是 $g_{p_L} + S_{L},_i$，其中 $S_{L},_i$ 我们所选的同色线段的权值和，设 $val_L = g_{p_L} + S_{L},_i$。

然后考虑把这玩意扔到线段树去维护，我们将线段先按颜色排序，同颜色按左端点排序，在这样的顺序下，我们每加入一条线段就是对一段连续的区间加上 $w_i$，和加入一个新的点，并查询所有和法 $L$ 中的最大值。

```cpp
#include<bits/stdc++.h>
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
#define mid (l + r >> 1)
using namespace std;
const int N = 2e5 + 10;
struct Seg{
	int l,r,c,w,id;
}seg[N];
int n,ord[N],f[N],g[N];
bool cmp1(int x,int y){
	if(seg[x].c != seg[y].c)return seg[x].c < seg[y].c;
	if(seg[x].l != seg[y].l)return seg[x].l < seg[y].l;
	return seg[x].r < seg[y].r;
}
bool cmp2(Seg x,Seg y){
	if(x.r != y.r)return x.r < y.r;
	return x.l > y.l;
}
struct SGT{
	int maxn,tag;
}t[N << 2];
void push_up(int x){
	t[x].maxn = max(t[ls(x)].maxn,t[rs(x)].maxn);	
}
void make_tag(int x,int k){
	t[x].maxn += k;
	t[x].tag += k;
}
void push_down(int x){
	if(t[x].tag != 0){
		make_tag(ls(x),t[x].tag);
		make_tag(rs(x),t[x].tag);
		t[x].tag = 0;
	}
}
void update(int x,int l,int r,int L,int R,int k){
	if(L <= l && r <= R){
		make_tag(x,k);
		return ;
	}
	push_down(x);
	if(L <= mid)update(ls(x),l,mid,L,R,k);
	if(R >= mid + 1)update(rs(x),mid + 1,r,L,R,k);
	push_up(x);
}
int query(int x,int l,int r,int L,int R){
	if(L <= l && r <= R){
		return t[x].maxn;
	}
	push_down(x);
	
	int res = 0;
	if(L <= mid)res = max(res,query(ls(x),l,mid,L,R));
	if(R >= mid + 1)res = max(res,query(rs(x),mid + 1,r,L,R));
	
	return res;
}
map<int,int>bg;
int ans;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	
	cin >> n;
	for(int i = 1;i <= n;i ++){
		cin >> seg[i].l >> seg[i].r >> seg[i].c >> seg[i].w;
		ord[i] = i;
	}
	
	sort(ord + 1,ord + 1 + n,cmp1);
	for(int i = 1;i <= n;i ++){
		seg[ord[i]].id = i;
		if(i == 1 || seg[ord[i - 1]].c != seg[ord[i]].c){
			bg[seg[ord[i]].c] = i; 
		}
	}
	
	sort(seg + 1,seg + 1 + n,cmp2);
	
	for(int i = 1;i <= n;i ++){
		    int L = 1,R = i - 1,p = 0;

        while(L <= R){
            int Mid = (L + R) >> 1;

            if(seg[Mid].r < seg[i].l){
                p = Mid;
                L = Mid + 1;
            }
            else R = Mid - 1;
        }

		int id = seg[i].id;
		int c = seg[i].c;
		
		update(1,1,n,bg[c],id,seg[i].w);
		update(1,1,n,id,id,g[p]);
		
		f[i] = query(1,1,n,bg[c],id);
		
		g[i] = max(g[i - 1],f[i]);
		
		
	}
	
	cout << g[n] << "\n"; 
	
	
	
	return 0;
} 
```
