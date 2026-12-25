# [题目传送门](https://www.luogu.com.cn/problem/P5665)

---

# 思路：

首先求出 $a$ 的前缀和数组 $s$。

考虑动态规划，令 $dp_{i,j}$ 表示以 $i$ 结尾，末尾有 $j$ 个为一组的最小答案，则状态转移方程为：$dp_{i,j} = \min [s_{i-j}-s_{i-j-k} \le s_i - s_{i-j}] dp_{i-j,k} + (s_i - s_{i-j})^2$。

朴素直接转移是 $O(N^3)$ 的，可以得到 $36pts$ 的好成绩。

考虑优化，对于求出最小的一个 $k$，使得 $s_{i-j}-s_{i-j-k} > s_i - s_{i-j}$，那么状态转移方程为：$dp_{i,j} = (s_i - s_{i-j})^2 + \min\limits_{l=1}^k dp_{i-j,l}$。

后面的一串可以提前前缀预处理好，现在的复杂度在求 $k$ 上，注意到 $s_{i,j} - s_{i-j-k}$ 是单调的，那么直接二分即可。

时间复杂度优化至 $O(N^2 \log N)$。

之后我们可以发现，若 $j$ 的单增的，则 $i-j-k+1$ 是单降的，那么我们直接对 $k$ 进行走指针即可，时间复杂度优化至 $O(N^2)$，可以拿到 $64pts$ 的好成绩。

因为我们这种 ```dp``` 的状态数都已经达到了 $N^2$，于是考虑找一些性质。

容易打表发现在合法情况下，满足 $dp_{i,j} \le dp_{i,j+1}$。

那么我们可以找到每个位置 $i$，记录一下 $f_i$ 表示 $\min dp_{i,j}$，且最后一段为 $[g_i,i]$，则状态转移方程为：$f_i = \min\limits_{j=0}^{i-1} [s_j-s_{g_j-1} \le s_i - s_j] f_j + (s_i - s_j)^2$。

此时我们就将状态时降至 $O(N)$ 级别，现在考虑来优化状态转移方程。

容易发现，当 $j$ 最大时，这个式子的值最小，所以我们需要求出一个最大的 $j$ 满足 $s_j-s_{g_j-1} \le s_i - s_j$，即：$2s_j - s_{g_j-1} \le s_i$。

注意到 $s_i$ 单增，我们可以维护一个 $2s_j - s_{g_j-1}$ 单增的单调队列，然后找到这个队列最后一个满足条件的 $j$，那么 $j$ 以前的数对答案无法造成贡献，将其弹出。

这样每个数至多被弹出一次，时间复杂度为 $O(N)$。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e7+10;
const int INF=0x3f3f3f3f3f3f3f3f3f3f3f3f;
const int mod=1ll<<30;
typedef __int128 __;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(__ x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
bool bg,op,ed;
__ t,ans;
int n,head=1,tail,s[N],g[N],Q[N];
int get(int l,int r){
	if(l>r){
	  	return 0;
	}
	if(l<1){
	  	return s[r];
	}
	return s[r]-s[l-1];
}
int date(int x){
	return 2ll*s[x]-s[g[x]-1];
}
signed main(){
	n=read();
	op=read();
	if(op==1){
		int x,y,z,m,p,l,r,pre=0;
		x=read();
		y=read();
		z=read();
		s[1]=read();
		s[2]=read();
		m=read();
		for(int i=3;i<=n;i++){
			s[i]=(x*s[i-1]+y*s[i-2]+z)%mod;
		}
		for(int i=1;i<=m;i++){
			p=read();
			l=read();
			r=read();
			for(int j=pre+1;j<=p;j++){
			  	s[j]=(s[j]%(r-l+1))+l;
			}
			pre=p;
		}
	}else{
		for(int i=1;i<=n;i++){
		  	s[i]=read();
		}
	}
	for(int i=1;i<=n;i++){
	  	s[i]+=s[i-1];
	}
	g[0]=Q[++tail]=0;
	g[1]=Q[++tail]=1;
	for(int i=2;i<=n;i++){
		while(date(Q[head+1])<=s[i]&&head+1<=tail){
		  	head++;
		}
		g[i]=Q[head]+1;
		t=get(g[i],i);
		while(date(i)<=date(Q[tail])&&tail>=head){
		  	tail--;
		}
		Q[++tail]=i;
	}
	for(int i=n;i>=1;i=g[i]-1){
	  	ans+=(__)(s[i]-s[g[i]-1])*(s[i]-s[g[i]-1]);
	}
	write(ans);
	cerr<<endl<<abs(&bg-&ed)/1048576<<"MB";
	return 0;
}
```
完结撒花~
