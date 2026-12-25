### Preface  
绝世“好”题。  
### Problem  
给一个 $n$ 位二进制数 $v$，$q$ 次操作，支持加减 $n$ 位二进制数 $x$，$x$ 可以被表示为 $a\times 2^b$，支持动态查询 $v$ 某一位的比特值。  
$|a|\leq 10^9,b\leq 3\times 10^7,n\leq 3\times 10^7,q\leq 10^6$。  

### Solution  
发现如果 $a$ 始终是正数的话这题就很呆，暴力均摊分析一下就是 $O(q\log a)$ 的，但是有负数的话均摊分析就失效了（补码的 $1$ 很多）。  

那么考虑一下 $|a|=1$ 的情况怎么做，然后尝试推广到全体。  

设 $s$ 为 $v$ 的位数组，即 $s$ 的每一个元素均为 $0$ 或 $1$，且 $\sum_{i=0}^ns_i\times 2^i = v$。  
显然，如果不需要进位或退位的话直接改，否则：  
如果执行的是加法操作，设 $c=\min_{s_i=0,i>b}i$，反转 $[b,c]$ 内的所有数。  
如果执行的是减法操作，设 $c=\min_{s_i=1,i>b}i$，反转 $[b,c]$ 内的所有数。  

于是 $|a|=1$ 这部分的分数可以用线段树+线段树上二分做到 $O(q\log n)$。

然后我们考虑推广到全部情况。  
如果直接暴力拆位然后套用上述方法是 $O(q\log n\log a)$ 的，鬼都知道过不了。  

但是如果这么看的话这两个 $\log$ 似乎消不去任意一个。  
考虑操作本质为二进制高精度运算，而其中有一个 $\log$ 是逐位运算得到的，容易联想到压位高精度，由于 $a\times 2^b$ 中的 $1$ 靠的都很近，所以很容易被压到一起。  

我们将 $v$ 每 $32$ 位压成一个 unsigned int，此时我们就不需要暴力拆每一位，可以直接把 $a\times 2^n$ 拆成至多两份，每一份在一个 unsigned int 里，最终的复杂度即为 $O(q\log n)$，可以轻松不卡常通过此题。  

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+10;
const int maxn=1e6;
int n,t1,t2,t3,op,a,b,k,flg;
ll OR[N<<2],AND[N<<2],lazy[N<<2],Max;
void pushdown(int rt){
	if(lazy[rt]){
		lazy[rt<<1]=lazy[rt];
		lazy[rt<<1|1]=lazy[rt];
		OR[rt<<1]=AND[rt<<1]=OR[rt];
		OR[rt<<1|1]=AND[rt<<1|1]=OR[rt];
		lazy[rt]=0;
	}
}
void ins(int rt,int left,int right,int x){
	if(left<right)pushdown(rt);
	if(left==right){
		OR[rt]+=x;AND[rt]+=x;
		//cout<<"pos: "<<left<<endl;
		//if(OR[rt]<0||OR[rt]>Max){
		//	cout<<OR[rt]<<" "<<x<<endl;
		//}
		assert(OR[rt]>=0&&OR[rt]<=Max);
		return;
	}
	int mid=(left+right)>>1;
	if(x==1){
		if(AND[rt<<1]!=Max){
			ins(rt<<1,left,mid,1);
		}else{
			OR[rt<<1]=AND[rt<<1]=0;
			lazy[rt<<1]=-1;
			ins(rt<<1|1,mid+1,right,1);
		}
	}else{
		if(OR[rt<<1]!=0){
			ins(rt<<1,left,mid,-1);
		}else{
			OR[rt<<1]=AND[rt<<1]=Max;
			lazy[rt<<1]=1;
			ins(rt<<1|1,mid+1,right,-1);
		}
	}
	OR[rt]=OR[rt<<1]|OR[rt<<1|1];
	AND[rt]=AND[rt<<1]&AND[rt<<1|1];
}
void update(int rt,int left,int right,int x,ll y){
	if(left<right)pushdown(rt);
	if(rt==1)flg=0;
	if(left==right){
		//cout<<"apos: "<<left<<endl;
		AND[rt]+=y;OR[rt]+=y;
		if(AND[rt]>Max){
			AND[rt]-=(Max+1);
			OR[rt]-=(Max+1);
			flg=1;
		}
		if(AND[rt]<0){
			AND[rt]+=(Max+1);
			OR[rt]+=(Max+1);
			flg=-1;
		}
		return;
	}int mid=(left+right)>>1;
	if(x<=mid)update(rt<<1,left,mid,x,y);
	else update(rt<<1|1,mid+1,right,x,y);
	if(flg){
		if(flg==1){
			if(mid>=x){
				if(AND[rt<<1|1]!=Max){
					ins(rt<<1|1,mid+1,right,1);
					flg=0;
				}else{
					lazy[rt<<1|1]=-1;
					AND[rt<<1|1]=OR[rt<<1|1]=0;
				}
			}
		}else{
			if(mid>=x){
				if(OR[rt<<1|1]!=0){
					ins(rt<<1|1,mid+1,right,-1);
					flg=0;
				}else{
					lazy[rt<<1|1]=1;
					AND[rt<<1|1]=OR[rt<<1|1]=Max;
				}
			}
		}
	}
	OR[rt]=OR[rt<<1]|OR[rt<<1|1];
	AND[rt]=AND[rt<<1]&AND[rt<<1|1];
}
ll query(int rt,int left,int right,int x){
	if(left<right)pushdown(rt);
	if(left==right)return AND[rt];
	int mid=(left+right)>>1;
	if(x<=mid)return query(rt<<1,left,mid,x);
	else return query(rt<<1|1,mid+1,right,x);
}
void upd(int a,int b){
	int pos=b/32;
	int d=b%32;
	ll now=0;
	if(a>=0){
		now=(1ll*a)<<d;
		if(now>Max){
			update(1,0,maxn,pos,now&Max);
			update(1,0,maxn,pos+1,now>>32);
		}else{
			update(1,0,maxn,pos,now);
		}
	}else{
		a=-a;
		now=(1ll*a)<<d;
		if(now>Max){
			update(1,0,maxn,pos,-(now&Max));
			update(1,0,maxn,pos+1,-(now>>32));
		}else{
			update(1,0,maxn,pos,-now);
		}
	}
}
int ask(int k){
	int pos=k/32;
	int d=k%32;
	unsigned int ans=query(1,0,maxn,pos);
	//cout<<ans<<"\n";
	return (ans>>d)&1;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>t1>>t2>>t3;
	Max=(1ll<<32)-1;int cnt=0;
	while(n--){
		//cout<<++cnt<<endl;
		cin>>op;
		if(op==1){
			cin>>a>>b;
			upd(a,b);
		}else{
			cin>>k;
			cout<<ask(k)<<"\n";
		}
		//for(int i=12;i>=0;i--)
		//	cout<<ask(i);
		//cout<<"\n";
	}
	return 0;
}

```
