给 $n$ 个灯泡，有两个坏的，初始全为 $0$，坏的灯泡一定不会连续取反两次，要在 $2\log_2n+3$ 次的操作以内找出这两个灯泡。

首先肯定要取反一次，不然全是 $0$ 肯定区分不了。

然后开始分类讨论。

1. 当两个坏灯泡均未取反时，直接二分查找，十分容易。

2. 当两个灯泡均取反时，再取反一次，肯定只剩这两个灯泡亮着，直接二分查找。

3. 当一亮一暗时，先查出暗的，再反转一次，现在只剩下原来两者的坏灯泡一定亮着，而原来暗的灯泡可能亮着。

#### 95pts：

记原来暗着的灯泡为 $a_0$，另一个坏灯泡为 $a_1$。
询问 $a_0$ 的状态，再继续二分，总共 $2+9\times 2+2$ 次。

#### 100pts：
既然已经知道了 $a_0$ 的位置，我们不妨让二分过程中不涉及到 $a_0$。

考虑到二分找 $a_1$ 的过程：设当前在考虑区间 $[l,r]$，令 $mid=\lfloor\frac{l+r}{2}\rfloor$，那么查看其中一边有没有 $1$，若有，则查找那一边，否则查找另一边。

这样做会因为询问的区间包含 $a_0$ 而导致算错，但只要询问时询问不包含 $a_0$ 的区间就能保证正确。这样做省去了询问 $a_0$ 的值的一次操作，总共 $21$ 次操作，可以通过。

代码：
```cpp
#include<bits/stdc++.h>
#define P pair<int,int>
#define F first
#define S second
#define MP make_pair
using namespace std;
int T,n,kn,v;
int IO(int op,int l,int r){int res=0;cout<<op<<' '<<l<<' '<<r<<endl;if(op==2) cin>>res;return res;}
int ck1(int l,int r,int o){
    if(l==r) return l;
    int mid=(l+r)>>1,q=IO(2,l,mid);
    if((!o&&q==mid-l+1)||(o&&!q)) return ck1(mid+1,r,o);
    return ck1(l,mid,o);
}
P ck2(int l,int r,int o){
    if(r-l==1) return MP(l,r);
    int mid=(l+r)>>1,q=IO(2,l,mid);
    if((o&&!q)||(!o&&q==mid-l+1)) return ck2(mid+1,r,o);
    if((o&&q==2)||(!o&&q==mid-l+1-2)) return ck2(l,mid,o);
    return MP(ck1(l,mid,o),ck1(mid+1,r,o));
}
int nck(int l,int r){
    if(l==r) return l;
	int mid=(l+r)>>1;
	if(kn<=mid){
		if(IO(2,mid+1,r)) return nck(mid+1,r);
		return nck(l,mid);
	}else{
		if(IO(2,l,mid)) return nck(l,mid);
		return nck(mid+1,r);
	}
	return 0;
}
void solve(){
    cin>>n,kn=0;IO(1,1,n);int q=IO(2,1,n);
    if(q==n){IO(1,1,n);P a=ck2(1,n,1);IO(3,a.F,a.S);return;}
    if(q==n-2){P a=ck2(1,n,0);IO(3,a.F,a.S);return;}
    kn=ck1(1,n,0);IO(1,1,n);IO(3,kn,nck(1,n));
}
int main(){cin>>T;while(T--) solve();return 0;}
```
