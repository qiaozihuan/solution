场切。（我固执地认为 T4 比 T5 难）

首先考虑怎么维护颜色段数。我们可以写一个struct维护左断电颜色 `L`，右端点颜色 `M`，总颜色段数 `R` 并开一个struct。合并时直接总颜色段数相加，如果左边的右端点颜色与右边的左端点颜色相同则颜色段数减一。代码如下：
```cpp
struct stt{
	int L,R,M;
	void operator=(int a){
		M=1;
		L=R=a;
	}
}O; 
inline stt operator+(stt a,stt b){
	if(a.M==0)return b;
	return{a.L,b.R,a.M+b.M-(a.R==b.L)};
}
```
特别的，我们可以开一个状态 `O` 表示空的序列的状态。

然后这样写线段树可以轻松获得 30pts。接下来我们考虑如何处理操作一。

容易发现，如果我们把整个序列分成长度为 $2^t(t<k)$ 的块，且每次操作一的时候如果 $x$ 的后 $t$ 位（二进制位）都是 $0$，那么操作时只会改变块与块之间的相对位置。相应的，如果 $x$ 只有后 $t$ 位有非零位，那么只有块内的顺序会被打乱，而块与块之间的相对位置不变。除此以外，设第一次操作一 $x$ 为 $a_1$，第二次操作一 $x$ 为 $a_2$，那么几次操作之后就相当于进行了一次 $x$ 为 $a_1 \oplus a_2 \oplus ...$ 的操作一。

据此我们可以将序列分成 $2^{\lfloor \frac{k}{2}\rfloor}$ 块，存一个 $tag$ 记录所有的操作一的 $x$ 后 $t$ 位的异或和，并预处理每一个块在进行了不同的操作一后的状态（即前文所说的 `L`，`R`，`M`），然后开一个 $R$ 数组来记录各个块之间的相对位置。进行操作一时维护 $tag$ 和 $R$ 即可，询问时和普通分块差别不大。

时间复杂度 $O(n \sqrt{n})$（比标算慢多了）。因此注意卡常。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=500005;
struct stt{
	int L,R,M;
	void operator=(int a){
		M=1;
		L=R=a;
	}
}O,s[1000][1000]; 
inline stt operator+(stt a,stt b){
	if(a.M==0)return b;
	return{a.L,b.R,a.M+b.M-(a.R==b.L)};
}
int T,k,m,t,t2,B,B2,n,a[1000][1000],b[1000],R[1000],TAG,R2[1000];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>T>>k>>m;
    t=k/2,t2=k-t;
    B=(1<<t),B2=(1<<t2);
    n=(1<<k);
    for(int i=0;i<B2;i++){
    	R[i]=i;//R的初始化
    	for(int j=0;j<B;j++){
    		cin>>a[i][j]; 
		}
		for(int k=0;k<B;k++){//块内预处理
			s[i][k]=O; 
			for(int j=0;j<B;j++){
				stt tmp;tmp=a[i][j^k];
				s[i][k]=s[i][k]+tmp;
			}
		}
	}
	int lst=0;
	for(int i=1;i<=m;i++){
		int op;
		cin>>op;
		if(op==1){
			int x;
			cin>>x;
			if(T)x^=lst;
			int xl=x>>t,xr=x-(xl<<t);
			TAG^=xr;
			for(int i=0;i<B2;i++){
				R2[i]=R[i^xl];
			}
			for(int i=0;i<B2;i++){
				R[i]=R2[i];
  			}
  			//对R的修改
		}else{
			int l,r;
			cin>>l>>r;
			if(T)l^=lst,r^=lst;
			if(l>r)swap(l,r);
			int Xl=l/B,Xr=r/B;
			stt ans=O;
			for(int i=l%B;i<B;i++){
				stt tmp;
				tmp=a[R[Xl]][i^TAG];
				ans=ans+tmp;
				if(i==r%B&&Xl==Xr){//注意l和r在一个块的情况。这里处理的比较丑陋
					goto ZHEN_CONTINUE;//真·continue
				}
			}
			for(int i=Xl+1;i<Xr;i++){
				ans=ans+s[R[i]][TAG];
			}
			for(int i=0;i<=r%B;i++){
				stt tmp;
				tmp=a[R[Xr]][i^TAG];
				ans=ans+tmp;
			}
			ZHEN_CONTINUE:;
			cout<<ans.M<<"\n";
			lst=ans.M;
		}
	}
}
```
