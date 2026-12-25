按照一般的套路，我们将答案转化为 $sum_r-sum_{l-1}$ 的形式。

考虑按照一般地数位DP计算答案。以下的位数从第 $0$ 位开始。

设 $f(i,j,k)$ 为前 $i$ 位，是否有最高位限制，是否有前导零的答案。

如何转移？注意到我们从 $i-1$ 推到 $i$ 需要计算第 $i$ 位的贡献。其余贡献可以直接加上。

设我们第 $i$ 位填 $k$，需要哪些信息呢？

注意到对于已经填好的 $0\sim i-1$ 位的每一个以 $i$ 位为右端点的子段，有贡献之和为 $k(1+b+b^2\dots b^{i})$，可以预处理 $p_i=b^i+p_{i-1}$，得到贡献为 $kp_i$。

然后对于以 $i$ 为右端点的子段的其他点的贡献，可以由以 $i-1$ 为右端点的子段得到。这里维护为 $w(i,j,k)$。

我们需要计算当前的数的个数 $c(i,j,k)$，以计算第 $i$ 位能产生多少个 $kp_i$。

综上，我们需要维护 $f(i,j,k),w(i,j,k),c(i,j,k)$。

而具体的转移方程，不难得出：

$$
\begin{aligned}
f(i,j,k)&=\sum_{x=0}^{up}f(i-1,q_1,q_2)+w(i-1,q_1,q_2)+c(i-1,q_1,q_2)xp_i\\
w(i,j,k)&=\sum_{x=0}^{up}w(i-1,q_1,q_2)+c(i-1,q_1,q_2)xp_i\\
c(i,j,k)&=\sum_{x=0}^{up}c(i-1,q_1,q_2)
\end{aligned}$$

其中 $q_1,q_2$ 是计算得出的新状态。

注意当我们填 $0$ 且填的是前导零的时候，$c,w$ 不参与转移。

这时候，我们就可以得到五十分代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1005050
#define int long long
const int p=20130427;
struct node{
	int s,w,c;
};
node mk(int s,int w,int c){
	return (node){s,w,c};
}
int pw[N],b,num[N],num1[N],num2[N];
node f[N][2][2];
node dfs(int now,int tag,int qd){
	if(now<0)return mk(0,0,1);
	if(f[now][tag][qd].s!=-1)return f[now][tag][qd];
	auto s=mk(0,0,0);
	int up=tag?num[now]:b-1;
	for(int i=0;i<=up;i++){
		auto a=dfs(now-1,tag&(i==up),qd&(i==0));
		if(i==0&&qd==1){
			s.s+=a.s;continue;
		}
		s.c+=a.c;
		s.s+=a.w+a.c*pw[now]%p*i%p+a.s;
		s.w+=a.w+a.c*pw[now]%p*i%p;
		s.s%=p,s.c%=p;s.w%=p;
	}
//	cout<<"  "<<now<<" "<<qd<<" "<<tag<<" "<<now<<" "<<s.s<<" "<<s.c<<"\n";
	f[now][tag][qd]=s;
	return s;
}
int init(int tag,int n){
	memset(f,-1,sizeof f);
	if(tag)num[0]--;
	if(num[0]==-1){
		num[0]=b-1;int tag=0;
		for(int i=1;i<=n-1;i++){
			if(num[i]==0)num[i]=b-1;
			else{
				tag=1;
				--num[i];break;
			}
		}
		if(!tag)return 0;
		if(!num[n-1])--n;
	}
//	for(int i=n-1;i>=0;--i)cout<<num[i];cout<<"\n";
	auto res=dfs(n-1,1,1);
//	cout<<"In: "<<res.c<<" "<<" "<<res.s<<"\n";
	return res.s;
}
bool check(int n){
	for(int i=n-1;i>=0;--i){
		if(num1[i]>num2[i])return 1;
		if(num1[i]<num2[i])return 0;
	}
	return 0;
}
int read(){
	int x=0;char ch=getchar();
	while(ch>'9'||ch<'0')ch=getchar();
	while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return x; 
}
signed main(){
	ios::sync_with_stdio(false);
	b=read();pw[0]=1;
	for(int i=1;i<=1e5;i++)pw[i]=pw[i-1]*b%p;
	for(int i=1;i<=1e5;i++)pw[i]=(pw[i]+pw[i-1])%p;
	int n1,n2;n1=read();
	for(int i=n1-1;i>=0;--i)num1[i]=read();
	n2=read();for(int i=n2-1;i>=0;--i)num2[i]=read();
	if(n1>=n2){
		if(n1>n2||check(n1)){
			for(int i=n1-1;i>=0;--i)num[i]=num1[i];
			int res=init(1,n1);
			for(int i=n2-1;i>=0;--i)num[i]=num2[i];
			num2[0]++;
			if(num2[0]==b){
				int d=1;
				for(int i=1;i<n2;i++){
					if(num[i]<b-1){
						d=0;num[i]++;break;
					}
					else num[i]=0;
				}
				if(d)num[++n2]=1;
			}
			res-=init(0,n2); 
			res=-res;
			cout<<(res%p+p)%p;//<<" XX\n"<<n1<<" "<<n2<<"\n";	
			return 0;
		}
	}
	for(int i=n1-1;i>=0;--i)num[i]=num1[i];
	int res=-init(1,n1);
	for(int i=n2-1;i>=0;--i)num[i]=num2[i];
	res+=init(0,n2);
	cout<<(res%p+p)%p<<"\n";
}
```

为什么会五十分呢？注意到转移的复杂度是 $O(B)$ 的。

这导致复杂度变成了 $O(B(N+M))$，会炸。

但观察转移方程，可以看出当填的 $x\neq up,x\neq 0$ 时，$q_1,q_2$ 是相同的，可以使用简单的加法原理进行合并。

注意 $up=0$ 的情况。

这样我们就成功把转移复杂度降到了 $O(1)$，成功 $O(N+M)$ 地解决了该问题。

```cpp
node dfs(int now,int tag,int qd){
	if(now<0)return mk(0,0,1);
	if(f[now][tag][qd].s!=-1)return f[now][tag][qd];
	auto s=mk(0,0,0);
	int up=tag?num[now]:b-1;
	if(!up){
		int i=0;
		auto a=dfs(now-1,tag&(i==up),qd&(i==0));
		if(i==0&&qd==1){
			s.s+=a.s;
		}
		else {
			s.c+=a.c;
			s.s+=a.w+a.c*pw[now]%p*i%p+a.s;
			s.w+=a.w+a.c*pw[now]%p*i%p;
			s.s%=p,s.c%=p;s.w%=p;
		}
	}
	else {	
		for(int i=0;i<=up;i+=up){
			auto a=dfs(now-1,tag&(i==up),qd&(i==0));
			if(i==0&&qd==1){
				s.s+=a.s;continue;
			}
			s.c+=a.c;
			s.s+=a.w+a.c*pw[now]%p*i%p+a.s;
			s.w+=a.w+a.c*pw[now]%p*i%p;
			s.s%=p,s.c%=p;s.w%=p;
		}
	}
	//1~up-1必然是一个状态
	int cnt=up-1;
	if(cnt>0){
		auto a=dfs(now-1,0,0);
		s.c+=a.c*cnt%p;
		s.s+=(a.w*cnt%p+a.c*pw[now]%p*((cnt*(cnt+1ll)/2ll)%p)+a.s*cnt%p);
		s.w+=a.w*cnt%p+a.c*pw[now]%p*((cnt*(cnt+1ll)/2ll)%p);
		s.w%=p,s.s%=p,s.c%=p;
	}
//	cout<<"  "<<now<<" "<<qd<<" "<<tag<<" "<<now<<" "<<s.s<<" "<<s.c<<"\n";
	f[now][tag][qd]=s;
	return s;
}
```
