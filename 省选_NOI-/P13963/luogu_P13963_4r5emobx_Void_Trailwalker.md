直接推式子。
$$
\sum\limits_{i = 1}^n \left( \min(f_i, g_i) - a_i \right)
$$
$$
=\sum\limits_{i = 1}^n \left( f_i + g_i - \max(f_i, g_i) - a_i \right)
$$
$$
=\sum f_i + \sum g_i - \sum \max(f_i,g_i) - \sum a_i
$$
注意到 $\max(f_i,g_i)$ 就是整个数组的最大值，$f,g$ 用吉司机线段树维护即可。
```cpp
#include<bits/stdc++.h>
#define int __int128 
using namespace std;
template<typename type_of_scan>
inline void scan(type_of_scan &x){
	type_of_scan f = 1;x = 0;char s = getchar();
	while(s<'0'||s>'9'){if(s=='-')f = -1;s = getchar();}
	while(s>='0'&&s<='9'){x = x * 10 + s - '0';s = getchar();}
	x *= f;
}
template<typename type_of_print>
inline void print(type_of_print x){
	if(x<0)putchar('-') , x = -x;
	if(x>9)print(x/10);
	putchar(x%10+'0');
}
struct segment{
	int l , r , mn , se , cnt;
	int lz , sum;
}tree[2][400005];
int n , m , a[100005] , f[100005] , g[100005] , maxn , sum;
void push_up(int i , int op){
	tree[op][i].mn = min(tree[op][i<<1].mn,tree[op][i<<1|1].mn) , tree[op][i].sum = tree[op][i<<1].sum + tree[op][i<<1|1].sum;
	if(tree[op][i<<1].mn==tree[op][i<<1|1].mn){
		tree[op][i].cnt = tree[op][i<<1].cnt + tree[op][i<<1|1].cnt;
		tree[op][i].se = min(tree[op][i<<1].se,tree[op][i<<1|1].se);
	}else if(tree[op][i<<1].mn<tree[op][i<<1|1].mn){
		tree[op][i].cnt = tree[op][i<<1].cnt , tree[op][i].se = min(tree[op][i<<1].se,tree[op][i<<1|1].mn);
	}else{
		tree[op][i].cnt = tree[op][i<<1|1].cnt , tree[op][i].se = min(tree[op][i<<1|1].se,tree[op][i<<1].mn);
	}
}
void push_down(int i , int op){
	if(tree[op][i<<1].mn<=tree[op][i].lz){
		tree[op][i<<1].sum += (tree[op][i].lz - tree[op][i<<1].mn) * tree[op][i<<1].cnt;
		tree[op][i<<1].mn = tree[op][i].lz , tree[op][i<<1].lz = tree[op][i].lz;
	}
	if(tree[op][i<<1|1].mn<=tree[op][i].lz){
		tree[op][i<<1|1].sum += (tree[op][i].lz - tree[op][i<<1|1].mn) * tree[op][i<<1|1].cnt;
		tree[op][i<<1|1].mn = tree[op][i].lz , tree[op][i<<1|1].lz = tree[op][i].lz;
	}
	tree[op][i].lz = 0; 
}
void update_max(int i , int l , int r , int k , int op){
	if(tree[op][i].mn>=k)return;
	else if(tree[op][i].l>=l&&tree[op][i].r<=r&&k<tree[op][i].se){
		tree[op][i].sum += (k - tree[op][i].mn) * tree[op][i].cnt , tree[op][i].mn = k , tree[op][i].lz = k;
	}else{
		push_down(i,op);
		if(tree[op][i<<1].r>=l)update_max(i<<1,l,r,k,op);
		if(tree[op][i<<1|1].l<=r)update_max(i<<1|1,l,r,k,op);
		push_up(i,op);
	}
}
void build(int i , int l , int r){
	tree[0][i].l = tree[1][i].l = l , tree[0][i].r = tree[1][i].r = r , tree[0][i].lz = tree[1][i].lz = 0;
	if(l==r){
		tree[0][i].sum = tree[0][i].mn = f[l] , tree[1][i].sum = tree[1][i].mn = g[l];
		tree[0][i].se = tree[1][i].se = 2e9 , tree[0][i].cnt = tree[1][i].cnt = 1;
		return;		
	}
	int mid = (l + r) >> 1;
	build(i<<1,l,mid) , build(i<<1|1,mid+1,r);
	push_up(i,0) , push_up(i,1);
}
void solve(){
	scan(n);sum = 0 , maxn = 0 , g[n+1] = 0; 
	for(int i=1;i<=n;i++)scan(a[i]) , maxn = max(maxn,a[i]) , sum += a[i];
	for(int i=1;i<=n;i++)f[i] = max(f[i-1],a[i]);
	for(int i=n;i>=1;i--)g[i] = max(g[i+1],a[i]);
	build(1,1,n);
	cin >> m;
	while(m--){
		int i , v;scan(i) , scan(v);
		sum += v , maxn = max(maxn,a[i]+v) , update_max(1,i,n,a[i]+v,0) , update_max(1,1,i,a[i]+v,1) , a[i] += v;
//		cout << tree[0][1].sum << " " << tree[1][1].sum << " " << maxn << " " << sum << "\n"; 
		print(tree[0][1].sum + tree[1][1].sum - maxn * n - sum);putchar('\n');
	}
} 
signed main(){
	int T;scan(T);
	while(T--)solve(); 
    return 0;
}
```
