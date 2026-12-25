出题人出这题的时候自己笑了没？？？

## 解法

发现转移的式子是 $3$ 项一个循环，考虑本次转移系数为 $k$，求出对于 $f_{k+1},f_{k+2},f_{k+2},k^2,k,1,S_k$ 七个项的递推式，它长得大概像是这样的：

$V_{ans}={\begin{bmatrix}
q    & 0 & p           & 1 & 3          & 2           & 0 \\
p q  & 0 & p^2 + q     & p+1 & 3p+5      & 2p+6        & 0 \\
p^2 q & q & p^3 + p q  & p^2 + p + 1 & 3p^2 + 5p + 7 & 2p^2 + 6p + 12 & 0 \\
0    & 0 & 0           & 1 & 6          & 9           & 0 \\
0    & 0 & 0           & 0 & 1          & 3           & 0 \\
0    & 0 & 0           & 0 & 0          & 1           & 0 \\
1    & 1 & 1           & 0 & 0          & 0           & 1
\end{bmatrix}}^nV_{begin}$

其中 $V_{ans}$ 为转移初态（其中 $k=3$），大概是 $\begin{bmatrix}
a \\
b \\
c \\
9 \\
3 \\
1 \\
0
\end{bmatrix}$，做一下矩阵快速幂然后根据 $n\space \mathrm{mod}\space 3$ 的不同给 $S_k$ 加上前两项即可，注意能少取模就少取模。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;

ull a,b,c,p,q,n,R;
ull r_clip;

struct mat{
	ull dt[7][7];
	ull* operator[] (int x){
		return dt[x];
	}
	mat(){
		memset(dt,0,sizeof(dt));
	}
	void set(vector<ull> v){
		for(int i=0;i<7;i++){
			for(int j=0;j<7;j++){
				dt[i][j]=v[i*7+j];
			}
		}
	}
	mat operator* (mat& other){
		mat res;
		for(int i=0;i<7;i++){
			for(int k=0;k<7;k++){
				ull cur=dt[i][k];
				for(int j=0;j<7;j++){
					res[i][j]+=cur*other[k][j];
					res[i][j]-=0-(res[i][j]>=r_clip)&r_clip;
				}
			}
		}
		for(int i=0;i<3;i++){
			for(int j=0;j<6;j++){
				res[i][j]%=R;
			}
		}
		for(int i=3;i<6;i++){
			for(int j=3;j<6;j++){
				res[i][j]%=R;
			}
		}
		for(int i=0;i<7;i++) res[6][i]%=R;
		return res;
	}
}trs,stt,mas;

mat idty(){
	mat res;
	for(int i=0;i<7;i++) res[i][i]=1;
	return res;
}

mat qpow(mat x,ull y){
	mat res=idty();
	for(;y;y>>=1,x=x*x) if(y&1) res=x*res;
	return res;
}

void solve(){
	cin>>a>>b>>c>>p>>q>>n>>R;
	stt.set({
		a,0,0,0,0,0,0,
		b,0,0,0,0,0,0,
		c,0,0,0,0,0,0,
		9,0,0,0,0,0,0,
		3,0,0,0,0,0,0,
		1,0,0,0,0,0,0,
		0,0,0,0,0,0,0
	});
	trs.set({
		q,0,p,1,3,2,0,
		p*q,0,p*p%R+q,p+1,3*p+5,2*p+6,0,
		(p*p)%R*q,q,(p*p)%R*p%R+p*q%R,p*p%R+p+1,(3*p)%R*p%R+5*p+7,2*p%R*p%R+6*p+12,0,
		0,0,0,1,6,9,0,
		0,0,0,0,1,3,0,
		0,0,0,0,0,1,0,
		1,1,1,0,0,0,1
	});
	for(int i=0;i<6;i++){
		for(int j=0;j<6;j++) trs[i][j]%=R;
	}
	r_clip=R*((1ull<<63)/R);
	mas=qpow(trs,n/3)*stt;
	ull res=mas[6][0];
	if(n%3>=1) res=(res+mas[0][0])%R;
	if(n%3>=2) res=(res+mas[1][0])%R;
	cout<<res<<'\n';
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```

::::

## 复杂度分析

设矩阵边长为 $c$，有时间复杂度 $O(Tc^3\log{n})$，空间复杂度 $O(c^3)$。
