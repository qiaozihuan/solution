本来开场半个小时后报的比赛，看 E 没人做就去做想抢首 A，但是做法太赤石导致晚于首 A 半个小时做出，然后看见有代码高尔夫就去压行，本来以为压一个所有选手最短解就够了，但是最后是要求 250B 以内，气笑了。不过 250B 以内的解法真的很美妙，但是这里空太大了，我不会。

[最长解](https://www.luogu.com.cn/record/305706684)是我的，哈哈。

感觉这题依照做法不同难度上下浮动会很大。
## 观察

我们不难发现对于 $G(n)=1\oplus2\oplus\cdots\oplus n$ 有：

$$
G(n)=
\begin{cases}
n,&n\bmod4=0\\
1,&n\bmod4=1\\
n+1,&n\bmod4=2\\
0,&n\bmod4=3
\end{cases}
$$

然后我们设 $k=\lfloor\log_2 n\rfloor$。
## 无解
当所有结点编号都小于 $2^{k+1}$ 时，但是异或不会产生更高位，所以一定有 $x<2^{k+1}$。

当 $n=2^k$ 时，只有结点 $n$ 第 $k$ 位为 $1$。也就是说对于任意一条路径，第 $k$ 位为 $1$ 当且仅当经过几点 $n$，又因为 $n$ 至少在某一条叶子路径上，而所有叶子路径的异或和都必须等于 $x$，于是所有叶子路径都必须经过 $n$。于是 $x$ 的第 $k$ 位必须是 $1$，即 $x\ge n$，同时要求 $x<2n$。

所以无解的情况是：
$$
\begin{cases}
n=2: & x=3\\
n=3: & x=0\\
n=2^k: & n\le x<2n\\
\text{else}: & x<2^{k+1}
\end{cases}
$$
## 构造

### 当 $n\bmod4\in\{0,1\}$ 时

此时 $G(n)\in[1,n]$，我们把 $G(n)$ 作为根。

令集合 $V=\{1,2,\dots,n\}\setminus\{T(n)\}$，因为所有点的异或和是 $G(n)$，去掉根后：

$$
\bigoplus_{v\in V}v=0
$$

令 $y=x\oplus G(n)$，那需要把 $V$ 分成两个非空集合 $A,B$，使得：

$$
\bigoplus_{v\in A}v=\bigoplus_{v\in B}v=y
$$

然后从根分别接出两条路径：

- 第一条路径经过 $A$ 中所有点。
- 第二条路径经过 $B$ 中所有点。

这样每条根到叶子的路径异或和都是 $T(n)\oplus y=x$。
### 选出集合 $A$

#### 当 $n\bmod4=0$ 时
此时根是 $n$，集合是 $V=\{1,2,\dots,n-1\}$。

如果 $n$ 不是 $2$ 的幂，则 $S$ 包含所有需要的 $2$ 的幂；如果 $n=2^k$，因为合法时 $x$ 的第 $k$ 位为 $1$，所以 $y=x\oplus n$ 的第 $k$ 位为 $0$，也只需要更低的 $2$ 的幂。

因此直接取 $A=\{2^j\mid y\text{ 的第 }j\text{ 位为 }1\}$ 即可。

#### 当 $n\bmod4=1$ 时
此时根是 $1$，集合是 $S=\{2,3,\dots,n\}$。它不仅包含 $3$，也包含所有需要的 $2$ 的幂。那么就有：

- 若 $y$ 是偶数，直接取 $y$ 的二进制中为 $1$ 的 $2$ 的幂；
- 若 $y$ 是奇数，先取 $3$，再令

$$
y'=y\oplus3
$$

然后用 $y'$ 的二进制位取 $2,4,8,\dots$。

这样

$$
3\oplus y'=3\oplus(y\oplus3)=y
$$

集合 $B=S\setminus A$ 的异或和也一定是 $y$，因为 $\bigoplus_{v\in S}v=0$，且 $y\ne0$，所以 $B$ 不会为空。
### 当 $n\bmod4\in\{2,3\}$ 时
这两种情况先构造 $n-1$ 或 $n-2$，再把新增点接在根的上方。

#### 当 $n\bmod4=2$ 时

我们先看 $1\sim n-1$，假设目标异或和是 $x'=x\oplus n$，然后把 $n$ 当作新的根，接在旧根上面。每条路径就多异或了一个 $n$，新异或和就是 $x'\oplus n=x$

#### 若 $n\bmod4=3$

先构造 $1\sim n-2$，目标异或和设为 $x'=x\oplus(n-1)\oplus n$，初始根节点为 $rt$。然后连成：$n\to n-1\to rt$。每条路径都会额外异或 $(n-1)\oplus n$，所以新异或和是$x'\oplus(n-1)\oplus n=x$。

### 特判

- $n=2$：只有一条边，异或和 $1\oplus2=3$，所以当且仅当 $x=3$ 时合法。
- $n=3$：只能是链 $1-2-3$，异或和 $1\oplus2\oplus3=0$，所以当且仅当 $x=0$。
## 复杂度
对于单组数据：
- 时间为 $O(n)$
- 空间复杂度 $O(n)$
## 代码
sheep32768：fg-phy(kmyy)
:::info[赛时第一发]
```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e6+10;
namespace STD{
	int f[N];
	inline int phy(int n){
		int r=n&3;
		if(r==0) return n;
		if(r==1) return 1;
		if(r==2) return n+1;
		return 0;
	}
	#define chk2(v) (!(v&(v-1))) 
	#define bct(x) __builtin_ctz(x) 
    void prt(int n){
        cout<<"f:\n";
        for(int i=1;i<=n;i++){
            cout<<f[i]<<" ";
        }
        cout<<"\n";
        
    }
	void init(int n,int x){
		int rt=phy(n);
		f[rt]=0;
		int fzj=x^phy(n);
		bool fzj0=((n&3)==1)&&(fzj&1);
		int fzj2=fzj0?(fzj^3):fzj;
        //prt(n);
		auto insert_A=[&](int v)->bool{//让我们看看v有没有插进去 
			if(v==rt) return 0;
			if(!(n&3)){//n%4==0根n剩余集合为 1~n-1
				if(!chk2(v)) return 0;
				int j=bct(v);
				return (fzj>>j)&1;
			}else{
				//其余位用2的幂处理
				if(v==3&&fzj0) return 1;
				if(v>=2&&chk2(v)){
					int j=bct(v);
					if(j>=1&&((fzj2>>j)&1)) return 1;
				}
				return 0;
			}
		};
		//对rt->A的所有点做父亲 
		auto wrk=[&](bool st)->void{
		    int pre=rt;
		    for(int v=1;v<=n;v++){
                //cout<<"tdebug1:\n";
		    	if(v!=rt&&(insert_A(v)^st)){
                    //cout<<v<<"\n";
			    	f[v]=pre;
				    pre=v;
			    }
		   }		
		};
        wrk(0);
        wrk(1);
		//去掉A的 
	}
	void work(){
		int n,x;
		cin>>n>>x;
		auto Noo=[&]()->void{
		    cout<<"No\n";
		};
        auto check=[](int n,int x)->bool{
		    if(n==2) return x==3;
		    if(n==3) return x==0;
            //n是2的幂时，只有n有最高位可以__，所以其他数据会狠狠的经过n，(*￣▽￣*)ブ			
		    if(chk2(n)){
			    return (n<=x&&x<2*n);
		    }
        	//所有编号都小于2^(k+1),异或不会产生更高位	    
		    return x<(1LL<<(32-__builtin_clz(n)));
		};
		if(!check(n,x)){
			return Noo();
		}
		int rt=1;
		if(n==2){
            //cout<<1<<"\n";
			f[1]=2,f[2]=0;
		}else if(n==3){
                    //cout<<2<<"\n";
			f[1]=0,f[2]=1,f[3]=2;
		}else if((n&3)==2){
                        //cout<<3<<"\n";
			init(n-1,x^n);
			while(f[rt]!=0) ++rt;
			f[n]=0,f[rt]=n;
		}else if((n&3)==3){
                    //cout<<4<<"\n";
			init(n-2,x^(n-1)^n);
			while(f[rt]!=0) ++rt;
			f[n]=0,f[n-1]=n,f[rt]=n-1;
		}else{
                        //cout<<5<<"\n";
			init(n,x);
		}
		cout<<"Yes\n";
		for(int i=1;i<=n;i++){
			cout<<f[i]<<" ";
		}
		cout<<"\n";
	}
}
void rw(){
	ios::sync_with_stdio(0);
	cin.tie(0);
}
int main(){
	//    TIME.start();
rw();
    int T=1;cin>>T;
    while(T--)STD::work();
//    TIME.stop();
//    freopen("p.txt","w",stdout);
//    cout<<TIME.get_us();
//    system("fc.out.out");
	return 0;
}
```
:::
:::info[简单压行后]
```cpp
#include<bits/stdc++.h>
using namespace std;
int f[100000],T;
#define Re return 
#define C(v) (!(v&v-1))
#define B __builtin_ctz
#define I while(f[rt]) ++rt
void init(int n,int x){int r=n&3,p=r==0?n:r==1?1:r==2?n+1:0,F=x^p,F0=(r==1)&&(F&1),F2=F^(F0*3);f[p]=0;auto A=[&](int v){if(!r)Re C(v)&&F>>B(v)&1;Re v==3&&F0||v>1&&C(v)&&F2>>B(v)&1;};for(int s=2,pre=p;s--;pre=p)for(int v=1;v<=n;v++)v!=p&&(A(v)^s)&&(f[v]=pre,pre=v);}int main(){cin>>T;while(T--){int n,x,rt=1;cin>>n>>x;if(n==2?x==3:n==3?x==0:C(n)?n<=x&&x<2*n:x<2LL<<__lg(n)){if(n==2)f[1]=2,f[2]=0;else if(n==3)f[1]=0,f[2]=1,f[3]=2;else if((n&3)==2){init(n-1,x^n);I;f[n]=0,f[rt]=n;}else if((n&3)==3){init(n-2,x^(n-1)^n);I;f[n]=0,f[n-1]=n,f[rt]=n-1;}else init(n,x);puts("Yes");for(int i=1;i<=n;i++) cout<<f[i]<<" \n"[i==n];}else puts("No");}}
```
:::
