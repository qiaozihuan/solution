~~场上因为多打了两处 ``*n`` 没调出来~~

首先我们假设直线方程是 $y=Ax+B$，考虑如何确定 $A,B$。

变形，有 $F=\sum f^2(d_i)+v_i^2-2f(d_i)v_i=A^2d_i^2+B^2+2ABd_i+v_i^2-2v_i(Ad_i+B)$

求偏导，有：
$$\frac{\partial F}{\partial A}=\sum d_i^2(2A)+2Bd_i-2v_id_i=0$$

$$\frac{\partial F}{\partial B}=\sum 2B+2Ad_i-2v_i=0$$

设 $P=\sum d_i^2,Q=\sum d_i,R=\sum v_id_i,S=\sum v_i$，那么,$2AP+2QB-2R=0,2nB+2AQ-2S=0$，解得：
$$A=\frac{nR-QS}{nP-Q^2},B=\frac{-QR+PS}{nP-Q^2}$$

注意到，$P,Q$ 都是只关于 $d$ 的量，因此本题中只有 $R,S$ 是根据随机而变化的量，我们高兴地发现，分母中全都是常量，如果分母有随机量，感觉比较难处理。

于是，我们设 $A=aR+bS,B=cR+dS$，其中 $a=\frac{n}{nP-Q^2},b=c=\frac{-Q}{nP-Q^2},d=\frac{P}{nP-Q^2}$，代入 $F$ 中，设 $X=ad_i+c,Y=bd_i+d$ 可得

$\begin{aligned}F&=\sum (X(\sum vd)+Y(\sum v)+v_i)^2\\&=\sum X^2(\sum vd)^2+2XY(\sum v)(\sum vd)+Y^2 (\sum v)^2-2Xv_i(\sum vd)-2Yv_i(\sum v)+v_i^2\end{aligned}$

展开一部分 $X$ 和 $Y$ ，有

$$F=\sum X^2(\sum vd)^2+2XY(\sum v)(\sum vd)+Y^2 (\sum v)^2-2(ad_i+c)v_i(\sum vd)-2(bd_i+d)v_i(\sum v)+v_i^2$$

那么设 $A_2=(\sum vd)^2,B_2=(\sum v)(\sum vd),C_2=(\sum v)^2,D_2=\sum v^2$，则有

$$F=((\sum X^2)-2a)A_2+((\sum 2XY)-2(b+c))B_2+((\sum Y^2)-2d)C_2+D_2$$

其中，$\sum X^2$ 之类的是有关 $d$ 的二次多项式，直接累加计算即可。

然后我们要求的就只有 $A_2,B_2,C_2,D_2$ 了，考虑期望的线性性，若用 $(\sum \text{E}v)^2$ 近似 $\text{E}(\sum v)^2$，则不同的项就为 $\sum \text{E}v^2-(\text{E}v)^2$。设

$$A=\sum \text{E}v,B=\sum (\text{E}v)^2,C=\sum \text{E}v^2,D=\sum d\text{E}v$$

$$E=\sum d(\text{E}v)^2,F=\sum d\text{E}v^2,G=\sum d^2(\text{E}v)^2,H=\sum d^2\text{E}v^2$$

则 $A_2=H+D^2-G,B_2=F+AD-E,C_2=C+A^2-B,D_2=C$，于是我们就做完了，$\sum d\text{E}v^2$ 之类的项直接用 $\frac{F_2(r_i)-F_2(l_i-1)}{r_i-l_i+1}$ 计算即可，其中 $F_2$ 是自然数平方和函数，表示 $\sum\limits_{i=1}^n i^2$。

总结：这是一道不可多得的锻炼代数变形技巧和期望性质运用的好题，

代码如下：

```cpp

#include<cstdio>
#include<algorithm>
const int N=5e5+7,mod=998244353,HF=(mod+1)/2,IV6=(mod+1)/6;
typedef long long ll;const ll Mod=mod;
struct MI
{
	int vl;MI():vl(0){}
	explicit MI(int z):vl(z){}
};
inline int _add(int x,int y){return x+y>=mod?x+y-mod:x+y;}
inline int _sub(int x,int y){return x>=y?x-y:x-y+mod;}
inline void _radd(int&x,int y){x+y>=mod?x+=y-mod:x+=y;}
inline void _rsub(int&x,int y){x>=y?x-=y:x-=y-mod;}
ll qpow(ll x,int y){ll r=1;for(;y;x=x*x%Mod,y>>=1)if(y&1)r=r*x%Mod;return r;}
inline MI operator+(MI x,MI y){return (MI)_add(x.vl,y.vl);}
inline MI operator-(MI x,MI y){return (MI)_sub(x.vl,y.vl);}
inline MI operator-(MI x){return (MI)_sub(0,x.vl);}
inline MI operator*(MI x,MI y){return (MI)((ll)x.vl*y.vl%Mod);}
inline void operator+=(MI&x,MI y){_radd(x.vl,y.vl);}
inline void operator-=(MI&x,MI y){_rsub(x.vl,y.vl);}
inline void operator*=(MI&x,MI y){x.vl=(ll)x.vl*y.vl%Mod;}
inline MI inv(MI x){return (MI)qpow(x.vl,mod-2);}
struct pii{MI x,y,z;};
inline pii operator*(pii a,MI n){return (pii){a.x*n,a.y*n,a.z*n};}
inline pii operator*(pii a,pii b){return (pii){a.x*b.x,a.x*b.y+a.y*b.x,a.y*b.y};}
MI d[N],Ls[N],Rs[N];
inline MI FS(MI x){return x*(x+MI(1))*MI(HF);}
inline MI FS2(MI x){return x*(x+MI(1))*(x+x+MI(1))*MI(IV6);}
int main()
{
	int n;scanf("%d",&n);
	MI ns=(MI)n,P,Q,aa,bb,cc,dd;
	MI A2v,B2v,C2v,D2v,A2c,B2c,C2c,D2c;
	
	MI A,B,C,D,E,F,G,H;
	for(int i=1;i<=n;++i)
	{
		scanf("%d%d%d",&d[i].vl,&Ls[i].vl,&Rs[i].vl);Ls[i]-=MI(1);
		
		P+=d[i]*d[i];Q+=d[i];
		
		MI vsm=FS(Rs[i])-FS(Ls[i]),vvsm=FS2(Rs[i])-FS2(Ls[i]),ivp=inv(MI(Rs[i]-Ls[i]));
		vsm*=ivp;vvsm*=ivp;
		
		A+=vsm;B+=vsm*vsm;C+=vvsm;
		D+=d[i]*vsm;E+=d[i]*vsm*vsm;F+=d[i]*vvsm;
		G+=d[i]*d[i]*vsm*vsm;H+=d[i]*d[i]*vvsm;
	}
	
	A2v=H+D*D-G;
	B2v=F+A*D-E;
	C2v=C+A*A-B;
	D2v=C;
	
	MI ivsab=inv(ns*P-Q*Q);
	aa=ns*ivsab;bb=cc=-Q*ivsab;dd=P*ivsab;
	pii X{cc,aa},Y{dd,bb},tmp;
	
	tmp=X*X;A2c+=tmp.z*P+tmp.y*Q+tmp.x*ns;
	tmp=X*Y*MI(2);B2c+=tmp.z*P+tmp.y*Q+tmp.x*ns;
	tmp=Y*Y;C2c+=tmp.z*P+tmp.y*Q+tmp.x*ns;
	tmp=X*-MI(2);A2c+=tmp.y;B2c+=tmp.x;
	tmp=Y*-MI(2);B2c+=tmp.y;C2c+=tmp.x;
	D2c=MI(1);
	
	
	MI ret=A2v*A2c+B2v*B2c+C2v*C2c+D2v*D2c;
	printf("%d",ret.vl);
	return 0;
}
```
