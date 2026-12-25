巧妙的官方题解做法。

$O(n^2)$ 的 dp 和用堆优化这个 dp 是简单的。

想要做到 $O(n)$，有一个比较直觉的将单调队列和单调栈结合起来的做法，但是是错的，会有后效性。

依旧维护最大值的单调队列，将所有点分为两类：在队首弹掉或在队尾弹掉。将第一种单独拉出来按上面那种方法做，不会有后效性。将第二种单独拉出来用单调栈维护，因为不会在前面弹。然后就做完了。

需要特别注意边界问题。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2.5e6+5,mod=1e9+7;
int t[N],L=1,R,lt[N],rt[N],ans,I;
int q[N],l=1,r,stk[N],top;
long long f[N];
int solve(int n, int k, int s[]){
	for(int i=n;i;--i) s[i]=s[i-1];
	#define Val(i) (f[max(lt[t[i]],I-k)]+s[t[i]])
	for(int i=n;i;--i){
		while(top&&s[stk[top]]<s[i]) lt[stk[top--]]=i;
		rt[i]=stk[top];
		stk[++top]=i;
	}
	top=0;
	for(int i=1;i<=n;++i){
		I=i;
		while(L<=R&&s[t[R]]<=s[i]) --R;
		t[++R]=i;
		while(L<=R&&i-k>=lt[t[L]]) ++L;
		while(top&&stk[top]>=R) --top;
		if(rt[i]&&rt[i]<=lt[i]+k){	
			if(!top||Val(stk[top])>Val(R)) stk[++top]=R;
		}else{
			while(l<=r&&Val(q[r])>Val(R)) --r;
			q[++r]=R;
		}
		while(l<=r&&q[l]<L) ++l;
		f[i]=1ll<<60;
		if(L>1) f[i]=Val(L-1); 
		if(l<=r) f[i]=min(f[i],Val(q[l]));
		if(top) f[i]=min(f[i],Val(stk[top]));
	}
	for(int i=n,w=1;i;--i,w=23ll*w%mod)
		ans=(1ll*ans+f[i]%mod*w%mod)%mod;
	return ans;
}


```
