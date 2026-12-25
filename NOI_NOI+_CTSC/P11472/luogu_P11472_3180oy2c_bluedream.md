题意看作给出 $n$ 个二元组 $(x_i,y_i)$，选出一个子集 $S$ 使得 $\min(\operatorname{xor}_{i\in S}x_i,\operatorname{xor}_{i\in S}y_i)$ 最大，这个形式和 [[ABC249G] Xor Cards](https://www.luogu.com.cn/problem/AT_abc249_g) 具有非常高的相似度。

直接模仿那题，将 $(x,y)$ 绑定为 $y\times 2^{31}+x$ 丢入线性基即可将二元组规模缩小到 $O(\log v)$ 且保证了所有 $y$ 非零的二元组的 $y$ 的最高位互不相同。

进行二分，判断答案是否能 $\ge k$，那么只需要求出当 $\operatorname{xor}_{i\in S} x_i\ge k$ 时 $\operatorname{xor}_{i\in S} y_i$ 的最大值，判断其是否同样 $\ge k$ 即可。

对后者从高至低贪心，此二元组后的所有二元组均可随意选且不会影响该位，于是将这个二元组后面所有二元组的 $x$ 放入线性基即可判断此二元组能否选或不选。

需要在二分外预处理每个后缀的 $x$ 值的线性基。

时间复杂度 $O\left(\sum n\log v+\log^3 v\right)$，极限数据下为 $O\left(\sum n\log^2 v\right)$。

参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
//read()
const int N=2e5+10;
int n,c,x[N],y[N];
struct LnB1{
    ll v[64];
    inline void clear(){
    	for(int i=0;i<=60;i++)
    		v[i]=0;
	}
    inline void ins(ll vt){
        for(int i=60;i>=0;i--){
            if(!(vt>>i&1)) continue;
            if(!v[i]){
                v[i]=vt;
                return ;
            }else vt^=v[i];
        }
    }
}L;
struct LnB2{
    int v[32];
    inline void clear(){
    	for(int i=0;i<=30;i++)
    		v[i]=0;
	}
    inline void ins(int vt){
        for(int i=30;i>=0;i--){
            if(!(vt>>i&1)) continue;
            if(!v[i]){ v[i]=vt;break; }
            else vt^=v[i];
        }
    }
    inline bool check(int x,int k){
    	for(int i=30;i>=0;i--)
    		x=max(x,x^v[i]);
    	return x>=k;
	}
}tp[64];
inline bool check(int k){
	pii vr=mpr(0,0);
	for(int i=1;i<=c;i++){
		int vx=vr.sec,vy=vr.fir;
		int nx=vx^x[i],ny=vy^y[i];
		pii nr(0,0);
		if(tp[i+1].check(nx,k)) nr=max(nr,mpr(ny,nx));
		if(tp[i+1].check(vx,k)) nr=max(nr,mpr(vy,vx));
		vr=nr;
	}
	return vr.fir>=k;
}
int main(){
	int T=read();
	while(T--){
		n=read();
		for(int i=1;i<=n;i++)
			x[i]=read();
		for(int i=1;i<=n;i++)
			y[i]=read();
		L.clear();
		for(int i=1;i<=n;i++)
			L.ins((y[i]*1ll<<31)+x[i]);
		c=0;
		for(int i=60;i>=0;i--)
			if(L.v[i])
				c++,x[c]=L.v[i]&((1ll<<31)-1),y[c]=L.v[i]>>31;
		for(int i=1;i<=c+1;i++)
			tp[i].clear();
		for(int i=c;i>=1;i--)
			tp[i]=tp[i+1],tp[i].ins(x[i]);
		int L=0,R=(1ll<<31)-1,ans=0;
		while(L<=R){
			int mid=0ll+L+R>>1;
			if(check(mid)) L=mid+1,ans=mid;
			else R=mid-1;
		}
		write(ans),putc('\n');
	}
	flush();
}
```

并非黄瓜。
