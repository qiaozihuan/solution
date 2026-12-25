# [P17482 标准答案](https://www.luogu.com.cn/problem/P17482) 题解
不会状压，于是就有了这篇**模拟退火**的题解。
## 解题思路
首先看到数据范围：$1\le n\le 18,1\le m\le 300$，看起来就很适合随机化啊！不如就用模拟退火吧。

显然可以从原来的解出发，随机改变一道题的标准答案来生成邻域解。于是你写出了下面的代码：
:::error[代码 1]
```cpp line-numbers
constexpr int N=20,M=303;
mt19937 RNG(time(0)^998244353);
int n,m,e[N];
bool s[N][M],best[M],t[M],nt[M];
int mxsum=0;
void SA(){
	int sum=0;
	double T=700000.0;
	for(int j=1;j<=m;j++){
		t[j]=best[j]=RNG()&1;	
	}
	for(int i=1;i<=n;i++){
		int r=0;
		for(int j=1;j<=m;j++){
			r+=t[j]==s[i][j];
		}
		sum+=abs(r-e[i]);
	}
	mxsum=sum;
	while(T>=1e-15){
		int x=RNG()%m+1,nsum=0;
		for(int i=1;i<=m;i++)nt[i]=t[i];
		nt[x]^=1;
		for(int i=1;i<=n;i++){
			int r=0;
			for(int j=1;j<=m;j++){
				r+=nt[j]==s[i][j];
			}
			nsum+=abs(r-e[i]);
		}
		if(nsum>sum||exp((nsum-sum)/T)>1.0*rand()/RAND_MAX){
			sum=nsum;
			for(int j=1;j<=m;j++){
				t[j]=nt[j];
			}
			if(sum>mxsum){
				for(int j=1;j<=m;j++){
					best[j]=t[j];
				}
				mxsum=sum;
			}
		}
		T*=0.999965;
	}
}
```
:::
提交，WA 了一些点。发现是模拟退火中，单次生成并更新邻域解太慢了，是 $\mathcal O(nm)$ 的。这极大地限制了模拟退火的参数。
:::info[优化 1]
首先，因为我们只随机改变一道题的标准答案作为邻域解，其它题目的标准答案是不变的，所以可以不把整个解的数组复制下来，只在原数组上改即可。不过要注意的是，如果生成的邻域解不被接受，那还要重新改回去。这样就省掉了 $\mathcal O(m)$ 的复制数组。
```cpp lines=3,11
while(T>=1e-15){
	int x=RNG()%m+1,nsum=0;
	t[x]^=1; // 直接在原数组上改
	// 用数组 t[] 计算邻域解的和 nsum
	// ...
	if(nsum>sum||exp((nsum-sum)/T)>1.0*rand()/RAND_MAX){
		// 接受邻域解，此时也不用把邻域解复制回来了
		// ...
		// 更新最优答案
	}else{
		t[x]^=1; // 不接受邻域解，再改回来
	}
	T*=0.999965;
}
```
:::
:::info[优化 2]
同样的原因，因为我们只随机改变一道题的标准答案作为邻域解，所以可以提前维护每个人的得分 $r_i$，再根据我们改变答案的这道题来更新得分。
```cpp
int j=RNG()%m+1,nsum=0;
t[j]^=1;
for(int i=1;i<=n;i++){
	if(s[i][j]==t[j]){
		// 如果改完题目的标准答案后，这个人的答案对了，说明原来是错的，这个人得分增加 1
		r[i]++;
	}else{
  // 反之，如果这个人答案错了，说明原来是对的，得分要减 1
		r[i]--;
	}
	nsum+=abs(r[i]-e[i]);
}
```
不接受时再改回来。
```cpp
t[j]^=1;
for(int i=1;i<=n;i++){
	if(s[i][j]==t[j]){
		r[i]++;
	}else{
		r[i]--;
	}
}
```
这样，单次拓展邻域解的时间复杂度就被压到了 $\mathcal O(n)$。
:::
:::info[优化 3]
即使是这样，我们还是很难通过这道题。我们可以使用一些常见优化增大通过概率。例如跑多轮模拟退火，每次取当前最优解作为初始解。

此外，似乎使用高版本 C++ 会快非常多。
:::
:::success[代码 2]
由于是模拟退火，所以还需要点运气才能通过这道题。

代码写得有些乱，见谅。
```cpp line-numbers
constexpr int N=20,M=303;
mt19937 RNG(time(0)^998244353);
int n,m,e[N],r[N];
bool s[N][M],best[M],t[M];
int mxsum=0;
void SA(){
	int sum=mxsum;
	double T=700000.0;
	for(int j=1;j<=m;j++){
		t[j]=best[j];
	}
	for(int i=1;i<=n;i++){
		r[i]=0;
		for(int j=1;j<=m;j++){
			if(t[j]==s[i][j]){
				r[i]++;
			}
		}
	}
	while(T>=1e-15){
		int j=RNG()%m+1,nsum=0;
		t[j]^=1;
		for(int i=1;i<=n;i++){
			if(s[i][j]==t[j]){
				r[i]++;
			}else{
				r[i]--;
			}
			nsum+=abs(r[i]-e[i]);
		}
		if(nsum>sum||exp((nsum-sum)/T)>1.0*rand()/RAND_MAX){
			sum=nsum;
			if(sum>mxsum){
				for(int i=1;i<=m;i++){
					best[i]=t[i];
				}
				mxsum=sum;
			}
		}else{
			t[j]^=1;
			for(int i=1;i<=n;i++){
				if(s[i][j]==t[j]){
					r[i]++;
				}else{
					r[i]--;
				}
			}
		}
		T*=0.9999;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>e[i];
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char ch;cin>>ch;
			s[i][j]=ch-'A';
		}
	}
	for(int j=1;j<=m;j++){
		best[j]=RNG()&1;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(best[j]==s[i][j]){
				r[i]++;
			}
		}
		mxsum+=abs(r[i]-e[i]);
	}
	for(int i=1;i<=25;i++){
		SA();
	}
	for(int i=1;i<=m;i++){
		cout<<(char)(best[i]+'A');
	}
	return 0;
}
```
:::
