## 思路
设 $f_i$ 为恰好填满前 $i$ 列的方案数。考虑 $m=0$ 时怎么做。发现前 $n$ 列可以是前 $n-1$ 列加上两个方形、前 $n-2$ 列加上一个 L 形和一个方形拼成大方形、前 $n-3$ 列加上两个 L 形拼成 $2 \times 3$ 的长方形得来。也即 $f_n=f_{n-1}+4f_{n-2}+2f_{n-3}$。矩阵加速递推可以拿 25pts。

若 $m\not = 0$，由于 $m\le 2\times 10^4$，考虑直接对这些格子特殊处理。发现一个特殊格只会影响之后两格的递推，所以只用特殊处理 $O(m)$ 个格子。分类讨论即可。

初始时令 $a_{-2}=a_{-1}=0,a_0=1$，这样可以省去对前两个格子的讨论。

时间复杂度应该是 $O(m\log n k^3)(k=3)$。
## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e5+5,M=2e4+10,mod=1e9+7;
ll n,m;
struct node {
	long long x,y;
} a[M];
bool cmp(node i,node j) {
	return i.y<j.y;
}
struct matrix {
	long long c[4][4];
	long long n,m;
	matrix() {
		memset(c,0,sizeof c);
	}
} A,B;
long long k;
matrix operator*(matrix &x,matrix &y) {
	matrix t;
	for(int i=1;i<=x.m;i++)
		for(int j=1;j<=y.n;j++)
			for(int k=1;k<=x.n;k++)
				t.c[i][j]=(t.c[i][j]+x.c[i][k]*y.c[k][j])%mod;
	t.m=x.m,t.n=y.n;
	return t;
}
void qpow(matrix &A,long long k) {
	matrix res;
	res.m=A.m,res.n=A.n;
	for(int i=1;i<=A.n;i++) res.c[i][i]=1;
	while(k>0) {
		if(k&1) res=res*A;
		A=A*A;
		k>>=1;
	}
	A=res; 
}
void sol(ll n,ll &a1,ll &a2,ll &a3) {//矩阵加速递推
	A.n=A.m=3;
	A.c[1][1]=1,A.c[1][2]=1,A.c[1][3]=0;
	A.c[2][1]=4,A.c[2][2]=0,A.c[2][3]=1;
	A.c[3][1]=2,A.c[3][2]=0,A.c[3][3]=0;
	B.n=3,B.m=1;
	B.c[1][1]=a1,B.c[1][2]=a2,B.c[1][3]=a3;
	qpow(A,n);
	B=B*A;
	a1=B.c[1][1],a2=B.c[1][2],a3=B.c[1][3];
}
int main() {
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++) cin>>a[i].x>>a[i].y;
	a[m+1].x=1,a[m+1].y=0,a[m+2].x=2,a[m+2].y=0;
	a[m+3].x=1,a[m+3].y=n+1,a[m+4].x=2,a[m+4].y=n+1;
	sort(a+1,a+m+5,cmp);
	ll a1=1,a2=0,a3=0,pos=0;
	for(int i=2;i<=m+4;i++) {
		if(pos!=a[i].y) sol(a[i].y-pos-1,a1,a2,a3),pos=a[i].y;
		//a1 当前位 a2 前一位 a3 前两位 填满的答案
		if(i==2) {
			pos++;
			if(a[3].y!=pos) a1=a2=1,a3=0;
			continue;
		}
		if(a[i].y!=a[i+1].y) {//这一格有一个
			if(a[i-1].y==a[i].y-1) a3=a2,a2=a1;//上一格有提前填的
			else {
				ll r=a2;
				a3=a2,a2=a1,a1=(a1+r)%mod;
			}
		} else a3=a2,a2=a1,i++;//这一格有两个
		pos++;//跳到后一个
		if(pos<=n&&a[i+1].y!=pos) {//离开有格子的区域
			if(a[i].y!=a[i-1].y) {//上一格有一个
				ll r=a2;
				a3=a2,a2=a1,a1=(a1+r)%mod;
			}
			else a3=a2,a2=a1;
			pos++;//跳到后一个
			if(pos<=n&&a[i+1].y!=pos) {//依然没有格子
				ll r=a2;
				a3=a2,a2=a1,a1=(4*r+a1)%mod;
			}
		}
	}
	cout<<a1<<endl;
}
```
笑点解析：我原本的矩阵开了 $100\times 100$ 导致跑得飞慢疯狂卡常卡不过去。
