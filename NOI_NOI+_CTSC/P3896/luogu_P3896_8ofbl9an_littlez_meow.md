你将在本题解看到为什么本题取模仍然能打表以及打表程序为什么这么快。

[题目指路](https://www.luogu.com.cn/problem/P3896)。

## 思路

首先发现 $n\le30$，假如所有数都是幸运数，答案也仅仅能达到 $10^{90}$。我们可以直接写 $90$ 位的高精度而不是取模。这为打表打下了基础。

考虑题目中 $g(x)$ 和 $l(x)$ 的定义，我们发现，如果两个数各个数位上数字组成的集合相同，则 $f(x)$ 的值也是相同的。

因此我们可以直接枚举集合。根据集合的无序性，我们可以将这个集合理解成一个不降的序列，值域为 $[0,9]$。

换句话说，其可以与 $1$ 行 $n$ 列的半标准杨表形成双射。根据半标准杨表的钩长公式，可以得到集合的个数为 $\prod\limits_{i=1}^n\dfrac{10+i}{n-i+1}=\dbinom{n+10}{10}$。

当 $n=30$ 时，其值约为 $8.5\times 10^8$，再加上高精度 $O(n^2)$ 的消耗，最多最多不超过 $900$ 秒。

事实上，开了 O2 后，仅需 $11$ 秒即可跑出答案。

关于最后的实现，可以写一个类似快读的东西，边读入边取模。

## 代码

给出打表程序。

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define ll long long
#define fir first
#define sec second
#define File(a) freopen(#a".in","r",stdin);freopen(#a".out","w",stdout)
using namespace std;
int n,p;
int num[31],cnt[11];
int a[32],b[32];
inline bool check(){
	memset(cnt,0,sizeof(cnt));
	F(i,1,n) a[i]=num[i],b[i]=num[n-i+1],++cnt[num[i]];
	F(i,1,n){
		a[i]-=b[i],a[i]<0&&(a[i]+=10,--a[i+1]),--cnt[a[i]];
		if(cnt[a[i]]<0) return 0;
	}
	return 1;
}
int ans[101],res[61],len;
inline void upd(){
	memset(res,0,sizeof(int)*(n<<1|1));
	F(i,0,n-1) F(j,0,n-1){
		res[i+j+1]+=a[i+1]*a[j+1];
		res[i+j+2]+=res[i+j+1]/10;
		res[i+j+1]%=10;
	}
	F(i,1,len) ans[i]+=res[i],ans[i]>=10&&(ans[i]-=10,++ans[i+1]);
	ans[len+1]&&(++len);
	return;
}
void dfs(int step,int mn){
	if(step==n+1){
		if(check()) upd();
		return;
	}
	F(i,mn,9){
		num[step]=i;
		dfs(step+1,i);
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	len=n<<1;
	dfs(1,0);
	R(i,100,1) cout<<ans[i];
	return 0;	
}
```

给出输出实现

```cpp
cin>>n>>p;
F(i,0,ans[n].length()-1) res=(res*10+ans[n][i]-'0')%p;
cout<<res;
```

完结撒花，不喜勿喷 qwq~
