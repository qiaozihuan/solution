一坨屎。

### 思路

令 $x$ 为满足这个格子为红色且右边的格子为白色的数量，$y$ 为这个格子为红色且下面的格子为白色的数量，则答案为 $2(x+y)$，考虑动态维护这两个东西。

考虑维护 $x$，$y$ 是类似的，令 $A_x$ 表示第 $x$ 行最后被修改的时间，$B_x$ 表示第 $x$ 列最后被修改的时间，且若染成红则是正数，否则是负数，我们考虑两个格子 $(x,y)$ 和 $(x,y+1)$ 的贡献，令 $a=B_y,b=B_{y+1},c=A_x$，分类讨论。

若 $\left|a\right|<\left|c\right|<\left|b\right|$，则当 $c>0,b<0$ 时有贡献。

若 $\left|b\right|<\left|c\right|<\left|a\right|$，则当 $c<0,a>0$ 时有贡献。

若 $\left|c\right|<\min(\left|a\right|,\left|b\right|)$，则当 $a>0,b<0$ 时有贡献。

其余情况没贡献。

容易发现上述情况都可以用树状数组简单维护，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,A[1000010],B[1000010];
struct Bit{
	int c[3000010];
	void add(int x,int y){for(;x<=3*n+2;x+=x&-x) c[x]+=y;}
	void add(int l,int r,int v){if(l>r) return ;add(l,v);add(r+1,-v);}
	int ask(int x){int ans=0;for(;x;x-=x&-x) ans+=c[x];return ans;}
}xA,yA,xB,yB,A1,A2,A3,B1,B2,B3;
signed main(){
	n=read();for(int i=1;i<=n;i++) A[i]=i,B[i]=n+i,xA.add(i,1),xB.add(n+i,1);A[n+1]=-(3*n+1);B[n+1]=-(3*n+2);yA.add(3*n+1,1);yB.add(3*n+2,1);
	A1.add(abs(A[n])+1,abs(A[n+1])-1,1);A3.add(1,min(abs(A[n]),abs(A[n+1]))-1,1);B1.add(abs(B[n])+1,abs(B[n+1])-1,1);B3.add(1,min(abs(B[n]),abs(B[n+1]))-1,1); 
	for(int T=1,ans=2*n;T<=n;T++){
		int op=read(),Op=read(),x=read();
		auto fA=[&](int i,int j){
			int x=A[i],y=A[j];
			if(abs(x)<abs(y)) return (y<0)*(xB.ask(abs(y)-1)-xB.ask(abs(x)))+(x>0&&y<0)*(xB.ask(abs(x)-1)+yB.ask(abs(x)-1));
			else return (x>0)*(yB.ask(abs(x)-1)-yB.ask(abs(y)))+(x>0&&y<0)*(xB.ask(abs(y)-1)+yB.ask(abs(y)-1));
		};
		auto fB=[&](int i,int j){
			int x=B[i],y=B[j];
			if(abs(x)<abs(y)) return (y<0)*(xA.ask(abs(y)-1)-xA.ask(abs(x)))+(x>0&&y<0)*(xA.ask(abs(x)-1)+yA.ask(abs(x)-1));
			else return (x>0)*(yA.ask(abs(x)-1)-yA.ask(abs(y)))+(x>0&&y<0)*(xA.ask(abs(y)-1)+yA.ask(abs(y)-1));
		};
		auto updA=[&](int i,int j,int v){
			int x=A[i],y=A[j];
			if(abs(x)<abs(y)&&y<0) A1.add(abs(x)+1,abs(y)-1,v);
			if(abs(y)<abs(x)&&x>0) A2.add(abs(y)+1,abs(x)-1,v);
			if(x>0&&y<0) A3.add(1,min(abs(x),abs(y))-1,v);
		};
		auto updB=[&](int i,int j,int v){
			int x=B[i],y=B[j];
			if(abs(x)<abs(y)&&y<0) B1.add(abs(x)+1,abs(y)-1,v);
			if(abs(y)<abs(x)&&x>0) B2.add(abs(y)+1,abs(x)-1,v);
			if(x>0&&y<0) B3.add(1,min(abs(x),abs(y))-1,v);
		};
		auto gA=[&](int i){int x=A[i];return (x>0)*B1.ask(abs(x))+(x<0)*B2.ask(abs(x))+B3.ask(abs(x));};
		auto gB=[&](int i){int x=B[i];return (x>0)*A1.ask(abs(x))+(x<0)*A2.ask(abs(x))+A3.ask(abs(x));};
		if(Op){
			ans-=fA(x-1,x)+fA(x,x+1)+gA(x); updA(x-1,x,-1);updA(x,x+1,-1);
			if(A[x]>0) xA.add(A[x],-1);else yA.add(-A[x],-1);
			A[x]=(op?1:-1)*(2*n+T);
			if(A[x]>0) xA.add(A[x],1);else yA.add(-A[x],1);
			updA(x-1,x,1);updA(x,x+1,1);ans+=fA(x-1,x)+fA(x,x+1)+gA(x);
		}
		else{
			ans-=fB(x-1,x)+fB(x,x+1)+gB(x);updB(x-1,x,-1);updB(x,x+1,-1);
			if(B[x]>0) xB.add(B[x],-1);else yB.add(-B[x],-1);
			B[x]=(op?1:-1)*(2*n+T);
			if(B[x]>0) xB.add(B[x],1);else yB.add(-B[x],1);
			updB(x-1,x,1);updB(x,x+1,1);ans+=fB(x-1,x)+fB(x,x+1)+gB(x);
		}cout<<(ans<<1)<<'\n';
	}
	return 0;
}
```
