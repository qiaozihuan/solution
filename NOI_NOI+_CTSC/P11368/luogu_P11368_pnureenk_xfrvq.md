设第 $j$ 次操作后序列为 $a_{j,1}\cdots a_{j,n}$，前缀 $\max$ 后序列为 $s_{j,1}\cdots s_{j,n}$。对于第 $t$ 次操作 $(x,y)$，设 $t^\prime$ 为 $a_x$ 下一次被修改的时间（即 $[t,t^\prime)$ 时间内 $a_x=y$）。将操作转化为：

+ 矩阵 $s_{[t,t^\prime),[x,n]}$ 对 $y$ chkmax。
+ 询问 $s_{[1,t],[1,x]}$ 矩阵和。

考虑对序列维做扫描线，维护 $s_{1,i}\cdots s_{m,i}$，操作相当于：区间 $[t,t^\prime)$ 对 $y$ chkmax，询问 $[1,t]$ 区间历史版本和。吉司机线段树维护历史版本和即可。

由于不会推标记，这里用矩阵乘法维护历史版本和。

这题需要对每个点维护两套标记：传给最小值的，传给所有值的。

代码中 `C,S,H` 分别代表最小值个数，区间和，区间历史和。

```cpp
const int N = 1e6 + 5,M = N * 4;

int n,m;
ll ans[N];

struct node{
	int x,y,i;
	bool operator<(const node& q) const { return x < q.x; }
} Q[N];

#define lc (i * 2)
#define rc (lc + 1)
#define mid ((L + R) / 2)
#define ls lc,L,mid
#define rs rc,mid + 1,R
#define id rg int i = 1,rg int L = 1,rg int R = m

int V1[M],V2[M];
struct vec{ int C; ll S,H; } S[M];
struct mat{ ll CS,SH,CH; } T1[M],T2[M],T0;

il vec mul(rg vec &a,rg mat &b){
	return (vec){a.C,a.C * b.CS + a.S,a.C * b.CH + a.S * b.SH + a.H};
}

il mat mul(rg mat &a,rg mat &b){
	return (mat){b.CS + a.CS,b.SH + a.SH,b.CH + a.CS * b.SH + a.CH};
}

il void psu(rg int i){
	if(V1[lc] < V1[rc]){
		V1[i] = V1[lc],V2[i] = min(V2[lc],V1[rc]);
		S[i].C = S[lc].C;
	} else if(V1[lc] > V1[rc]){
		V1[i] = V1[rc],V2[i] = min(V2[rc],V1[lc]);
		S[i].C = S[rc].C;
	} else {
		V1[i] = V1[lc],V2[i] = min(V2[lc],V2[rc]);
		S[i].C = S[lc].C + S[rc].C;
	}
	S[i].S = S[lc].S + S[rc].S;
	S[i].H = S[lc].H + S[rc].H;
}

il void psd(rg int i){
	if(T1[i].CS || T1[i].SH || T1[i].CH || T2[i].CS || T2[i].SH || T2[i].CH){
		if(V1[lc] <= V1[i]) S[lc] = mul(S[lc],T1[i]),T1[lc] = mul(T1[lc],T1[i]),T2[lc] = mul(T2[lc],T2[i]),V1[lc] = V1[i];
		else S[lc] = mul(S[lc],T2[i]),T1[lc] = mul(T1[lc],T2[i]),T2[lc] = mul(T2[lc],T2[i]);
		if(V1[rc] <= V1[i]) S[rc] = mul(S[rc],T1[i]),T1[rc] = mul(T1[rc],T1[i]),T2[rc] = mul(T2[rc],T2[i]),V1[rc] = V1[i];
		else S[rc] = mul(S[rc],T2[i]),T1[rc] = mul(T1[rc],T2[i]),T2[rc] = mul(T2[rc],T2[i]);
		T1[i].CS = T1[i].SH = T1[i].CH = T2[i].CS = T2[i].SH = T2[i].CH = 0;
	}
}

il void build(id){
	if(L == R) V1[i] = 0,V2[i] = 2e9,S[i].C = 1;
	else build(ls),build(rs),psu(i);
}

il void upd(rg int l,rg int r,rg int x,id){
	if(l <= L && R <= r){
		if(x <= V1[i]) return;
		if(x < V2[i]){
			T0.SH = 0,T0.CH = 0,T0.CS = x - V1[i],V1[i] = x;
			S[i] = mul(S[i],T0),T1[i] = mul(T1[i],T0);
		} else if(L != R) psd(i),upd(l,r,x,ls),upd(l,r,x,rs),psu(i);
		return;
	}
	psd(i);
	if(l <= mid) upd(l,r,x,ls);
	if(r > mid) upd(l,r,x,rs);
	psu(i);
}

ll qry(int l,int r,id,ll s = 0){
	if(l <= L && R <= r) return S[i].H;
	psd(i);
	if(l <= mid) s = qry(l,r,ls);
	if(r > mid) s += qry(l,r,rs);
	return s;
}

int main(){
	n = read(),m = read();
	for(rg int i = 1;i <= m;++i) Q[i].i = i,Q[i].x = read(),Q[i].y = read();
	stable_sort(Q + 1,Q + m + 1);
	build();
	for(rg int i = 1,t = 1;i <= n;++i){
		for(int j = t;Q[j].x == i;++j)
			upd(Q[j].i,Q[j + 1].x xc== i ? Q[j + 1].i - 1 : m,Q[j].y);
		T0.CS = 0,T0.SH = 1;
		S[1] = mul(S[1],T0),T1[1] = mul(T1[1],T0),T2[1] = mul(T2[1],T0);
		for(;Q[t].x == i;++t) ans[Q[t].i] = qry(1,Q[t].i);
	}
	for(int i = 1;i <= m;++i) print(ans[i]),putchar('\n');
	return flush(),0;
}
```
