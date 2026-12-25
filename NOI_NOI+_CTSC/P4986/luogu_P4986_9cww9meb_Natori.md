>[洛谷 P4986 逃离](https://www.luogu.com.cn/problem/P4986)

相当于求函数 $f(x)=C^2(x)-A^2(x)-B^2(x)$ 在 $[L,R]$ 内的零点。

考虑牛顿迭代，过 $(x_0,f(x_0))$ 作 $y=f(x)$ 的切线 $y=f'(x_0)x+b$，代入 $(x_0,f(x_0))$ 得到 $b=f(x_0)-f'(x_0)x_0$，故 $y=f'(x_0)x+f(x_0)-f'(x_0)x_0=f(x_0)+f'(x_0)(x-x_0)$。切线与 $x$ 轴交点的横坐标 $x=x_0-\frac{f(x_0)}{f'(x_0)}$。

本题中，$f'(x)=2C(x)C'(x)-2A(x)A'(x)-2B(x)B'(x)$，可以直接代入牛顿迭代计算，初值取 $\frac{L+R}{2}$ 可以通过。

```
#include<bits/stdc++.h>
using namespace std;
bool Mbegin;
void File_Work(){
	freopen("test.in","r",stdin);
	freopen("test.out","w",stdout);
}
typedef double Ld;
const int N=1e5+8;
const Ld eps=1e-6;
int a,b,c;
Ld L,R;
vector<Ld> A,B,C,A1,B1,C1;
Ld get(vector<Ld> f,Ld x){
	Ld res=0;
	for(int i=(int)f.size()-1;i>=0;i--)
		res=res*x+f[i];
	return res;
}
void mian(){
	cin>>a>>b>>c>>L>>R;
	A.resize(a+1);
	A1.resize(a);
	B.resize(b+1);
	B1.resize(b);
	C.resize(c+1);
	C1.resize(c);
	for(int i=0;i<=a;i++){
		cin>>A[i];
		if(i>=1)
			A1[i-1]=1.0*i*A[i];
	}
	for(int i=0;i<=b;i++){
		cin>>B[i];
		if(i>=1)
			B1[i-1]=1.0*i*B[i];
	}
	for(int i=0;i<=c;i++){
		cin>>C[i];
		if(i>=1)
			C1[i-1]=1.0*i*C[i];
	}
	Ld ans=(L+R)/2.0;
	bool ok=0;
	for(int i=27;i>=0;i--){
		Ld Ax=get(A,ans),Bx=get(B,ans),Cx=get(C,ans),A1x=get(A1,ans),B1x=get(B1,ans),C1x=get(C1,ans);
		Ld Fx=Cx*Cx-Ax*Ax-Bx*Bx;
		if(fabs(Fx)<eps){
			cout<<fixed<<setprecision(9)<<ans;
			ok=1;
			break;
		}
		Ld F1x=2.0*Cx*C1x-2.0*Ax*A1x-2.0*Bx*B1x;
		ans=min(R,max(L,ans-Fx/F1x));
	}
	if(ok==0)
		cout<<"Inconsistent!";
}
bool Mend;
int main(){
//	File_Work();
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cerr<<fixed<<setprecision(3)<<(&Mbegin-&Mend)/1048576.0<<" MB\n\n\n";
	int testnum=1;
//	cin>>testnum;
	while(testnum--)
		mian();
	cerr<<"\n\n\n"<<fixed<<setprecision(0)<<1e3*clock()/CLOCKS_PER_SEC<<" ms";
	return 0;
}
```

```long double``` 咋过不了第一个点捏。。。
