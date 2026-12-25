## 题外话

这是一篇极易上手的题解，虽然篇幅长，但是耐心看是一定能看懂的！~~话说红名怎么那么难升，我只是想攒估值啊。~~

## 思路

#### Part 1

$f_i$ 表示在 $i$ 处建仓库的最小费用。

$f_i=f_j+c_i+\sum\limits_{k=j+1}^{i-1}p_k(x_i-x_k)$。其中 $j \le i$。这里是要取最小值的，方便观感省略。

意思是：在 $i$ 处建仓库的最小费用 $=$ 上一个仓库建设点之前花的总费用 $+$ 建仓库的费用 $+$ 转移费用。

当然方程写成 $f_i=f_j+c_i+ \sum\limits_{k=j+1}^{i}p_k(x_i-x_k)$ 会更美观，也不影响结果，因为 $x_i-x_i=0$。

---

#### Part 2

因为 $x_i$ 在这里是固定的，所以可以考虑把 $x_i$ 拆出来，那么 $f_i=f_j+c_i+x_i \times \sum\limits_{k=j+1}^{i}p_k-\sum\limits_{k=j+1}^{i}p_kx_k$。

预处理前缀和数组 $s_i=\sum\limits_{k=1}^{i}p_k$，$S_i=\sum\limits_{k=1}^{i}p_kx_k$，再次简化转移式。

$$f_i=f_j+c_i+x_i \times (s_i-s_j)-(S_i-S_j)$$

此时出现了交叉项（关于 $i,j$ 的函数乘在一起），我们有理由发现这是斜率优化可以做到的。

---

#### Part 3

回顾一下普通斜率优化的流程吧：

1. 确定什么时候一个决策更优。队头和队内下一个比较，不优就删。
2. 用队头更新 $f_i$。
3. 维护凸包，如果加入点 $i$ 之后不再单调，那么不断删去中间那个点。

假设有两个位置 $x_1 < x_2$，且从 $x_1$ 转移更优，那么 $f_{x_1}+c_i+x_i \times (s_i-s_{x_1})-(S_i-S_{x_1}) < f_{x_2}+c_i+x_i \times (s_i-s_{x_2})-(S_i-S_{x_2})$

移项数去掉相同的，把定值留在一边，得到：

$$x_i < \dfrac{f_{x1}+S_{x_1}-f_{x2}-S_{x_2}}{s_{x_1}-s_{x_2}}$$

所以 1 的比较方式很显然了。那么这道题就做完了。

## 代码

码力差的话，这边可以手把手教你写代码，但是学费需要一个赞。~~【数据删除】如果喜欢作者的可以顺便把关注点了。~~

下文中有 ```#define int long long``` 的恶俗，不要模仿我。


#### Part 1：建变量并预处理前缀和

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define For(i,l,r) for(int i=l;i<=r;i++)
int n;
const int N=1e6+10;
int x[N],p[N],c[N];
int s[N],S[N],q[N],f[N];
/*小写s是pi的前缀和，大写S是pi*xi的前缀和*/ 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	For(i,1,n){
		cin>>x[i]>>p[i]>>c[i];
		s[i]=s[i-1]+p[i];
		S[i]=S[i-1]+p[i]*x[i];
	}
	return 0;
}

```

#### Part 2：写斜率判断函数

按照上述式子脑补出点对，然后根据这些点计算斜率。特别注意分母为 $0$ 的情况，如果放任不管会出错，赋值成对应符号的无穷大就好了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define For(i,l,r) for(int i=l;i<=r;i++)
int n;
const int N=1e6+10;
int x[N],p[N],c[N];
int s[N],S[N],q[N],f[N];
/*小写s是pi的前缀和，大写S是pi*xi的前缀和*/ 
#define db double
db getSlope(int i,int j){
	db dy=f[i]+S[i]-f[j]-S[j];
	db dx=s[i]-s[j];
	if(!dx){
		if(dy>0)return 1e18;
		else return -1e18;
	}
	return (db)dy/dx;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	For(i,1,n){
		cin>>x[i]>>p[i]>>c[i];
		s[i]=s[i-1]+p[i];
		S[i]=S[i-1]+p[i]*x[i];
	}
	return 0;
}

```
#### Part 3: dp 转移和凸包维护

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define For(i,l,r) for(int i=l;i<=r;i++)
int n;
const int N=1e6+10;
int x[N],p[N],c[N];
int s[N],S[N],q[N],f[N];
/*小写s是pi的前缀和，大写S是pi*xi的前缀和*/ 
#define db double
db getSlope(int i,int j){
	db dy=f[i]+S[i]-f[j]-S[j];
	db dx=s[i]-s[j];
	if(!dx){
		if(!dy)return 0;
		if(dy>0)return 1e18;
		if(dy<0) return -1e18;
	}
	return (db)1.0*dy/dx;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	For(i,1,n){
		cin>>x[i]>>p[i]>>c[i];
		s[i]=s[i-1]+p[i];
		S[i]=S[i-1]+p[i]*x[i];
	}
	int l=1,cnt=0;
	f[0]=0;q[++cnt]=0;
	For(i,1,n){
		while(l<cnt&&getSlope(q[l],q[l+1])<=x[i])l++;
		
		/*噢对了为什么这里是<=，因为反正都一样
		不如多弹掉一个 ^V^
		
		噢对了为什么是l<cnt? cnt是q大小，l是队头下标，
		怎么可能队头下标超过大小嘛，等于也不行，
		不然哪里来的下一个元素q[l+1]
		*/ 
		
		f[i]=f[q[l]]+c[i]+x[i]*(s[i]-s[q[l]])-(S[i]-S[q[l]]);
		/*q[l]就是最优转移点j*/ 
		if(!p[i])f[i]=min(f[i],f[i-1]); 
		while(l<cnt&&getSlope(q[cnt-1],q[cnt])>=getSlope(q[cnt-1],i))cnt--;//共线其实弹不弹都可以
		q[++cnt]=i;
	}
	int tot=n;
	int ans=f[n];
	while(tot&&s[tot]==s[tot-1]){
		tot--;//防止 pi=0，找所有的
		ans=min(ans,f[tot]);
	}
	cout<<ans;
	return 0;
}

```

#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define For(i,l,r) for(int i=l;i<=r;i++)
int n;
const int N=1e6+10;
int x[N],p[N],c[N];
int s[N],S[N],q[N],f[N];
#define db double
db getSlope(int i,int j){
	db dy=f[i]+S[i]-f[j]-S[j];
	db dx=s[i]-s[j];
	if(!dx){
		if(!dy)return 0;
		if(dy>0)return 1e18;
		if(dy<0) return -1e18;
	}
	return (db)1.0*dy/dx;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	For(i,1,n){
		cin>>x[i]>>p[i]>>c[i];
		s[i]=s[i-1]+p[i];
		S[i]=S[i-1]+p[i]*x[i];
	}
	int l=1,cnt=0;
	f[0]=0;q[++cnt]=0;
	For(i,1,n){
		while(l<cnt&&getSlope(q[l],q[l+1])<=x[i])l++;
		f[i]=f[q[l]]+c[i]+x[i]*(s[i]-s[q[l]])-(S[i]-S[q[l]]);
		if(!p[i])f[i]=min(f[i],f[i-1]); 
		while(l<cnt&&getSlope(q[cnt-1],q[cnt])>=getSlope(q[cnt-1],i))cnt--;
		q[++cnt]=i;
	}
	int tot=n;
	int ans=f[n];
	while(tot&&s[tot]==s[tot-1]){
		tot--;
		ans=min(ans,f[tot]);
	}
	cout<<ans;
	return 0;
}

```
