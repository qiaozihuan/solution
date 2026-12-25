Problem 3
---
考虑等价为最大化最终得分，先开个桶 $cnt_i$ 表示 $c$ 中 $i$ 的个数。

对于 $cnt_i=0$，若存在时刻 $k\le i$ 则 $ans\le i$。

枚举 $cnt$ 的 $k$ 可达非零极长连续段 $x$，假设最终答案经过 $x$ 到 $k$ 之间的所有段，这些段可以用于 $+1$ 或 $-1$。则先消耗（优先用只能 $-1$ 的）$cnt_i$ 以 $-1$  达到这个段，然后简单计算即可。

```cpp
#pragma target("avx512f,sse2,sse3,sse4,sse4.2")
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=2e6+10,V=1e6+5;
int t,n,k,k2,cnt[N],sum[N],now,maxx,flag;
const int MB=1<<20;
struct FastIO{
	char ib[MB+100],*p,*q;
	char ob[MB+100],*r,stk[128];
	int tp;
	FastIO(){p=q=ib,r=ob,tp=0;}
	~FastIO(){fwrite(ob,1,r-ob,stdout);}
	char read_char(){
		if(p==q){
			p=ib,q=ib+fread(ib,1,MB,stdin);
			if(p==q)return 0;
		}
		return *p++;
	}
	template<typename T>
	void read_int(T& x){
		char c=read_char(),l=0;
		for(x=0;!isdigit(c);c=read_char())l=c;
		for(;isdigit(c);c=read_char())x=x*10-'0'+c;
		if(l=='-')x=-x;
	}
	void write_char(char c){
		if(r-ob==MB)r=ob,fwrite(ob,1,MB,stdout);
		*r++=c;
	}
	template<typename T>
	void write_int(T x){
		if(x<0)write_char('-'),x=-x;
		do stk[++tp]=x%10+'0';
		while(x/=10);
		while(tp)write_char(stk[tp--]);
	}
}IO;
int main(){
	IO.read_int(t);
	while(t--){
		memset(cnt,0,sizeof cnt);
		memset(sum,0,sizeof sum);
		now=flag=0;
		IO.read_int(n);IO.read_int(k);
		maxx=-V;
		for(int i=1,x;i<=n;i++){
			IO.read_int(x);
			cnt[x]++;
		}
		for(int i=1;i<=V;i++) if(cnt[i]) sum[i]=sum[i-1]+cnt[i];
		k2=k;
		while(sum[k2]) k2++;
		for(int i=k2,x,y,s;i>=1;i--){
			if(!sum[i]) flag=1;
			if(sum[i]&&flag){
				// 需要减一次数 
				x=max(0,now+(k-i));
				// 剩余加减次数
				s=n-now;
					if(x<=s-sum[i]){
	//					printf("A %d %d %d\n",i,x,s);
						// 在更低点减一
						maxx=max(maxx,min(i+1,min(k,i)+sum[i]-(s-sum[i]-x)));
					}
					else{
	//					printf("B %d %d %d\n",i,x,s);
						maxx=max(maxx,min(i+1,min(k,i)+(s-x)));
					}
				now+=sum[i];
				flag=0;
			}
		}
		if((n+k+maxx)&1) maxx--;
		printf("%d\n",(maxx-(k-n))/2); // 最多题数 
	}
	return 0;
}


/*

10 7
2 2 3 3 3 4 4 5 5 6


*/
```
