首先，对于一个确定的排列，我们发现 $n$ 个 $l_i$ 为左端点 $i$ 为右端点的区间一定只会构成包含或者不交的关系，这个是容易证明的。具体可以考虑如果两个区间相交但不包含的话就不符合定义了。   
然后我们想对于一个给定重排过后的 $l$ 序列，从 $1$ 开始尝试确定每一个位置原本的 $l_i$。首先 $l_i$ 一定是小于 $i$ 的，然后我们把 $l$ 序列中所有小于 $i$ 且还没被选择的部分都拿出来，这个时候我们发现真实的 $l_i$ 一定是取到拿出来的数里面最大的数。  
考虑如何证明这个结论。首先 $i$ 前面的对应的 $l_i$ 都已经确定了，那么剩下的还未被选择的数只能放到 $i$ 或 $j$ 满足 $j$ 大于 $i$ 的 $l_i$ 或者 $l_j$ 中。这个时候 $l_i$ 如果不选择能选的数里面最大的数，则一定会产生两个不存在包含关系并且相交的区间，那就不合法了。   
所以可以先给 $l$ 排序，然后拿一个栈，每次把小于 $i$ 的数丢进栈里，然后 $l_i$ 取栈顶。   
$r$ 序列也是同样的道理。  
通过上述的构造可以看出原本的 $l,r$ 一定也是唯一的。然后我们可以唯一确定最小值的位置，找出最小值之后就把序列分成了相互独立的两个区间，又可以分别找到两个区间最小值的位置，这样递归的过程实际上是建立了排列的笛卡尔树。在树结构已经确定了的情况下合法的排列可以简单计算。具体其实就是这个树结构合法拓扑序的个数。    

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,mod=998244353;
int n,l[N],r[N],top,st[N],L[N],R[N],ls[N],rs[N],fac[N],inv[N];
int ksm(int a,int b){int s=1;
	for(;b;b>>=1,a=1ll*a*a%mod)if(b&1)s=1ll*s*a%mod;
	return s;
}
int C(int n,int m){return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;}
int dfs(int l,int r,int x){
	if(l>=r)return 1;
	int s1=dfs(l,x-1,ls[x]),s2=dfs(x+1,r,rs[x]);
	return 1ll*s1*s2%mod*C(r-l,x-l)%mod;
}
int read(){int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+ch-'0',ch=getchar();
	return x*f;
}
int main(){fac[0]=1;
	for(int i=1;i<=N-1;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[N-1]=ksm(fac[N-1],mod-2);
	for(int i=N-1;i>=1;i--)inv[i-1]=1ll*inv[i]*i%mod;
	scanf("%d",&n);
	for(int i=1;i<=n;i++)l[i]=read();
	for(int i=1;i<=n;i++)r[i]=read();
	sort(l+1,l+n+1),sort(r+1,r+n+1),reverse(r+1,r+n+1);
	int j=0;
	for(int i=1;i<=n;i++){
		while(j+1<=n&&l[j+1]<i)j++,st[++top]=l[j];
		L[i]=st[top--];
	}
	j=0,top=0;
	for(int i=n;i>=1;i--){
		while(j+1<=n&&r[j+1]>i)j++,st[++top]=r[j];
		R[i]=st[top--];
	}
	int rt=0;
	for(int i=1;i<=n;i++){
		if(L[i]==0&&R[i]==n+1)rt=i;
		else if(R[i]==n+1)rs[L[i]]=i;
		else if(L[i]==0)ls[R[i]]=i;
		else if(L[R[i]]==L[i])ls[R[i]]=i;
		else rs[L[i]]=i;
	}
	printf("%d\n",dfs(1,n,rt));
	return 0;
}

```
