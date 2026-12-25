我们声称本题所有题解的做法两两交集之并为空，这辈子没见过这么鲜活的题解区。

---

为了简短一下篇幅，记 $a_{S}$ 表示 $\displaystyle \prod_{i\in S} x_i$ 项前面的系数，然后将 $S$ 写作一个长 $n$ 的二进制串表示这个元素是否在 $S$ 里。

我们考虑说，他这个方程组很有特点，把 $n=3$ 列出来：

$$
\begin{aligned}
a_{000}+a_{100}+a_{010}+a_{001}+a_{110}+a_{101}+a_{011}+a_{111}=r_{000}\\
a_{000}+a_{100}+a_{010}-a_{001}+a_{110}-a_{101}-a_{011}-a_{111}=r_{001}\\
a_{000}+a_{100}-a_{010}+a_{001}-a_{110}+a_{101}-a_{011}-a_{111}=r_{010}\\
a_{000}+a_{100}-a_{010}-a_{001}-a_{110}-a_{101}+a_{011}+a_{111}=r_{011}\\
a_{000}-a_{100}+a_{010}+a_{001}-a_{110}-a_{101}+a_{011}-a_{111}=r_{100}\\
a_{000}-a_{100}+a_{010}-a_{001}-a_{110}+a_{101}-a_{011}+a_{111}=r_{101}\\
a_{000}-a_{100}-a_{010}+a_{001}+a_{110}-a_{101}-a_{011}+a_{111}=r_{110}\\
a_{000}-a_{100}-a_{010}-a_{001}+a_{110}+a_{101}+a_{011}-a_{111}=r_{111}
\end{aligned}
$$

注意到将方程全部加起来后除了 $a_{000}$ 之外其他项全部消掉，于是我们快乐的求出了 $a_{000}$。

思考：能不能以同样的方式把其他的也求出来？

举个例子，将含有 $-a_{100}$ 的方程全部乘上 $-1$，然后发现现在全部加起来的话就只剩 $a_{100}$ 一项了。

我们猜测将含有 $-a_S$ 的方程全部乘上 $-1$，然后加起来就只剩 $a_S$ 一项了。

:::success[证明]{open}
将方程分为两部分，一部分含有 $+a_S$，一部分含有 $-a_S$。易证除了 $a_0$ 和 $a_S$ 其他都会在各自的部分内相互消干净，然后 $a_0$ 也被乘上 $-1$ 后消掉了。
:::
很好现在只需要快速得到符号为负的方程右端之和就可以了。将方程从上到下编号为 $0$ 到 $7$，注意到对于 $a_{100},a_{010},a_{001}$ 的前的符号为负，当且仅当这个 $a_S$ 的 $S$ 的二进制表示和该方程的编号的按位与不为 $0$。~~虽然这个其实是我故意排的。~~

再次简短篇幅，记 $b_S$ 表示满足 $a_S$ 前的符号为负的方程编号的集合，则上面的性质表达为

$$b_{\{i\}}=\{k|k\land2^i\ne0\}$$

（$\land$ 是按位与）

注意到 $b_S$ 的一个性质：

$$b_S=\bigoplus_{i\in S}b_{\{i\}}$$

人话：把 $S$ 里的每个元素单独拉出来，计算这个元素符号为负的方程集合，然后全部异或起来。（应该能看出来）

:::success[证明]{open}
首先我们要说明这个排列到底是怎么排的，其实编号的二进制就是代表了在这一位取值为 $-1$ 的 $x$ 的集合。例如 $001$ 就表示 $x_1=-1$ 其他是 $1$。（这个题目是 1-index 就很难受）

然后考虑说，$a_S$ 的符号为负，也就是说 $S$ 里包含的一堆 $x$ 中为负的恰好有奇数个，也就是对于 $i\in S$ 的 $a_{\{i\}}$ 符号为负的恰好有奇数个，证毕。
:::

那看到这里有人就要直接划走去写代码了，然后写到一半发现：

等等，集合异或之后再求和要怎么搞啊？

确实不好搞。按照上面的排列方法，$b_{\{i\}}$ 会是 $2^{n-i}$ 个区间的并。

显然我不会位运算科技，但是我会格雷码。

考虑按照[这个](https://www.luogu.com.cn/problem/P5657)经典的构造方式，每一位的变换次数刚好是 $2^0,2^1,\dots,2^{n-1}$。

我们把这两个东西一大一小两两匹配乘起，刚好每一项都是 $2^{n-1}$，加起来就是 $n2^{n-1}$。

讲人话：把 $b_{\{i\}}$ 组成区间多的放在格雷码的高位，这样变动次数就少，就能把总修改次数压下来。

然后就可以用线段树维护区间和，支持区间乘 $-1$。由于这个线段树结构优美而且格雷码支持我们乱搞所以可以做到 $n2^n$。（由于每次我们要把线段树的同层几乎全部改一遍所以可以把上面的懒标记全部下传，最后改完了再统一更新，不影响复杂度）。

输入有小数，乘上 $100$ 转整数，然而这个破题还卡精度，解决方案看代码。

:::error[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define llg long long
int n,nn,grey[1<<20];
struct tree{
	llg tr;
	int lz;
}tr[1<<21];
void input(){
	cin>>n;
	nn=1<<n;
	string cin_s;
	double cin_f;
	int cin_t;
	for(int i=0;i<nn;++i,cin_t=0){
		cin>>cin_s>>cin_f;
		for(int j=0;j<n;++j)if(cin_s[j]=='-')cin_t|=1<<j;
		if(cin_f>0)tr[cin_t+nn].tr=cin_f*100+0.5;
		else tr[cin_t+nn].tr=cin_f*100-0.5;
	}
}
void init(){
	for(int i=nn-1;i>=1;--i)tr[i].tr=tr[i<<1].tr+tr[i<<1|1].tr;
	for(int i=0;i<n;++i){
		for(int j=0;j<1<<i;++j)grey[j|1<<i]=grey[j];
		grey[1<<i]=i+1;
	}
}
llg ans[1<<20];
void add(int x){
	int xx=1<<x;
	for(int i=1;i<xx;++i)if(tr[i].lz){
		tr[i<<1].tr*=-1,tr[i<<1].lz^=1;
		tr[i<<1|1].tr*=-1,tr[i<<1|1].lz^=1;
		tr[i].lz=0;
	}
	for(int i=xx+1;i<xx<<1;i+=2)tr[i].tr*=-1,tr[i].lz^=1;
	for(int i=xx-1;i>=1;--i)tr[i].tr=tr[i<<1].tr+tr[i<<1|1].tr;
}
void solve(){
	for(int i=0,now=0;i<nn;++i){
		if(i)add(grey[i]),now^=1<<n-grey[i];
		ans[now]=tr[1].tr;
	}
}
llg gcd(llg x,llg y){
	llg z=0;
	x=(x<0?-x:x),y=(y<0?-y:y);
	while(y)z=x,x=y,y=z%y;
	return x;
}
vector<int>out_x;
void out(int x,int y){
	if(ans[x]){
		int t1=ans[x],t2=100<<n;
		int t3=gcd(t1,t2);
		t1/=t3,t2/=t3;
		if(t2==1)cout<<t1<<" ";
		else cout<<t1<<"/"<<t2<<" ";
		for(int i=0;i<out_x.size();++i)cout<<"x"<<out_x[i];
		cout<<"\n";
	}
	for(int i=y+1;i<=n;++i){
		out_x.push_back(i);
		out(x|1<<i-1,i);
		out_x.pop_back();
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	input();
	init();
	solve();
	out(0,0);
	return 0;
}
```
:::

然而这个代码并不能通过，因为这道题的空间限制是 $16.6$MB。

观赏数据范围，$r$ 范围都在 $[-100,100]$，再乘 $100$ 就是 $[-10000,10000]$，再乘 $2^n$ 刚好爆 `int`。

考虑说有 $2^n-1$ 个 $r=100$，$1$ 个 $r=99.99$，约分约不掉一点，那我没招了，我直接用 $5$ 个 `unsigned char` 模拟 `__int40`，`bitset` 记录懒标记，格雷码现场计算，刚好卡过。

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define llg long long
int n,nn;
struct int40{
	unsigned char a[5];
	void inv(){
		for(int i=0;i<5;++i)a[i]=~a[i];
		++a[0];
		for(int i=0;i<4&&a[i]==0;++i)++a[i+1];
	}
	void set(llg x){
		for(int i=0;i<5;++i,x>>=8)a[i]=x&255;
	}
	llg ll(){
		llg rt=0;
		if(a[4]>>7){
			inv();
			for(int i=4;i>=0;--i)rt=rt<<8|a[i];
			inv();
			return -rt;
		}else{
			for(int i=4;i>=0;--i)rt=rt<<8|a[i];
			return rt;
		}
	}
	friend int40 operator +(int40 x,int40 y){
		int40 rt;
		rt.set(x.ll()+y.ll());
		return rt;
	}
}tr[1<<21];
bitset<1<<21>lz;
void input(){
	cin>>n;
	nn=1<<n;
	string cin_s;
	double cin_f;
	int cin_t;
	for(int i=0;i<nn;++i,cin_t=0){
		cin>>cin_s>>cin_f;
		for(int j=0;j<n;++j)if(cin_s[j]=='-')cin_t|=1<<j;
		if(cin_f>0)tr[cin_t+nn].set(cin_f*100+0.5);
		else tr[cin_t+nn].set(cin_f*100-0.5);
	}
}
void init(){
	for(int i=nn-1;i>=1;--i)tr[i]=tr[i<<1]+tr[i<<1|1];
}
int40 ans[1<<20];
void add(int x){
	int xx=1<<x;
	for(int i=1;i<xx;++i)if(lz[i]){
		tr[i<<1].inv(),lz[i<<1]=lz[i<<1]^1;
		tr[i<<1|1].inv(),lz[i<<1|1]=lz[i<<1|1]^1;
		lz[i]=0;
	}
	for(int i=xx+1;i<xx<<1;i+=2)tr[i].inv(),lz[i]=lz[i]^1;
	for(int i=xx-1;i>=1;--i)tr[i]=tr[i<<1]+tr[i<<1|1];
}
int calc(int x){
	for(int j=0;;++j)if(x>>j&1)return j+1;
}
void solve(){
	for(int i=0,now=0;i<nn;++i){
		if(i)add(calc(i^i>>1^i-1^i-1>>1)),now^=1<<n-calc(i^i>>1^i-1^i-1>>1);
		ans[now]=tr[1];
	}
}
llg gcd(llg x,llg y){
	llg z=0;
	x=(x<0?-x:x),y=(y<0?-y:y);
	while(y)z=x,x=y,y=z%y;
	return x;
}
vector<int>out_x;
void out(int x,int y){
	if(ans[x].ll()){
		int t1=ans[x].ll(),t2=100<<n;
		int t3=gcd(t1,t2);
		t1/=t3,t2/=t3;
		if(t2==1)cout<<t1<<" ";
		else cout<<t1<<"/"<<t2<<" ";
		for(int i=0;i<out_x.size();++i)cout<<"x"<<out_x[i];
		cout<<"\n";
	}
	for(int i=y+1;i<=n;++i){
		out_x.push_back(i);
		out(x|1<<i-1,i);
		out_x.pop_back();
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	input();
	init();
	solve();
	out(0,0);
	return 0;
}
```
:::

~~成功拿下本题最劣解。~~

总结：建议加上多组数据并降低时限至 $200$ms，这样我们就有了一道融合了[快速读入](https://www.luogu.com.cn/problem/P10815)、[挑战](https://www.luogu.com.cn/problem/P4604)、[无处存储](https://www.luogu.com.cn/problem/P8353)的[格雷码](https://www.luogu.com.cn/problem/P5657)绝世好题。
