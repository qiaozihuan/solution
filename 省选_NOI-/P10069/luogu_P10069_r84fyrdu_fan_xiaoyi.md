# P10069 [CCO 2023] Flip it and Stick it
## 思路
$\vert T\vert\le3$，显然是大分讨。  
首先考虑减少情况，若可以通过翻转或反转变成相同的串，那么本质相等，视为同一种情况。  
那么现在剩余 $6$ 种情况：$1,10,11,100,101,111$。  
+ $T=1$：不管咋翻转都无法让已经有的 $1$ 消失，故 $S$ 中不能含有 $1$，若不含有无需修改，若含有则无解。
+ $T=10$：转化一下，相当于不能有任何 $1$ 后面有 $0$，也即所有 $0$ 都在串的最前面，每一段连续 $0$ 都可以通过一次翻转换到最前面，故输出不在开头的 $0$ 段数量即可。
+ $T=11$：不能有连续 $1$ 出现，也就是说最多的 $1$ 的情况大概是 $10101\dots 10101$ 状物，$1$ 的数量最多比 $0$ 的大 $1$，否则无解，然后对于 $111\dots$ 这样的段，需要的操作次数是长度减一，全部累加即可。
+ $T=100$：这个东西只需要将所有 $100$ 子串中的 $00$ 翻转到最前面，也即输出 $100$ 子串数量。
+ $T=101$：发现这个串经过翻转之后仍然存在，只能考虑从中间破坏，手玩发现 $10\textcolor{red}{110}1$ 可以通过选定标红部分同时破坏掉两个子串，若存在单独子串还要单独进行一次破坏，即输出子串数量除以二，向上取整。
+ $T=111$：最难的一个部分，为保证可读性放到后面讨论。

对于 $T=111$ 的情况，换成人话就是不能有连续的三个 $1$。  
首先判断无解，$1$ 最多有 $0$ 数量乘二加二，大概是 $11011\dots11011$。  
我们参考 $T=11$ 的情况，考虑使用 $0$ 隔开 $1$。  
用一个数组 $x$ 存储每个 $0$ 之间以及它们与开头，结尾之间分别有多少个 $1$。  
对于形似 $011\textcolor{red}{101010}1011$ 的结构可以通过翻转标红部分把一个 $x_a$ 中的 $1$ 转到一个 $x_b$ 中，推广可得可以通过一次操作使得 $x_a\to x_a-k,x_b\to x_b+k$ 这样。  
最后的状态是所有 $x_i$ 都要 $\le2$，所以要把比 $2$ 大的转移给比 $2$ 小的。  
有 $x_i$ 为 $0$ 或 $1$，分别可以转移 $2$ 和 $1$ 个，为了转移次数最少优先转移给 $x_i=0$，不够的话再转给 $x_i=1$ 即可。
## 代码
```cpp
#include<bits/stdc++.h> 
#define fir first
#define sec second
#define int long long
#define pii pair<int,int>
#define double long double
#define amax(a,b) a=max(a,b)
#define fep(i,s,e) for(int i=s;i<e;i++)
#define pef(i,s,e) for(int i=s;i>e;i--)
#define rep(i,s,e) for(int i=s;i<=e;i++)
#define per(i,s,e) for(int i=s;i>=e;i--)
namespace FastIO{
	template<typename T>inline void read(T &x){
		x=0;int f=1;char c=getchar();
		for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
		for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);x*=f;
	}
	inline void read(char &c){
        c=getchar();
        while(isspace(c))c=getchar();
    }
    inline void read(std::string &s){
        s.clear();char c=getchar();
		for(;isspace(c);c=getchar());
		for(;!isspace(c)&&c!=EOF;c=getchar())s+=c;
    }
	template<typename T,typename...Args>
    void read(T &x,Args&...args){
        read(x);read(args...);
    }
	template<typename T>void print(T x){
		if(x<0)x=-x,putchar('-');
		if(x>9)print(x/10);
		putchar((x%10)^48);
	}
	inline void print(char c){
		putchar(c);
	}
	inline void print(std::string s){
		fep(i,0,s.size())putchar(s[i]);
	}
	inline void print(const char*s){
    	while(*s)putchar(*s++);
	}
	template<typename T,typename...Args>
    void print(const T &x,const Args&...args){
        print(x);print(args...);
    }
}
using namespace std;
using namespace FastIO;
string s,t;
void solve1(){
	int flg=0;
	fep(i,0,s.size())if(s[i]=='1')flg=1;
	if(flg)print(-1);else print(0);
}
void solve10(){
	int frt=0,ans=0;
	fep(i,0,s.size()){
		if(s[i]=='1'){frt=1;continue;}
		if(s[i]=='0'&&frt==0)continue;
		if(s[i]!=s[i-1])ans++;
	}
	print(ans);
}
void solve11(){
	int cnt0=0,cnt1=0,ans=0;
	fep(i,0,s.size()){
		if(s[i]=='0')cnt0++;
		if(s[i]=='1')cnt1++;
	}
	if(cnt1>cnt0+1)print(-1),exit(0);
	fep(i,1,s.size()){
		if(s[i]=='1'&&s[i-1]=='1')ans++;
	}
	print(ans);
}
void solve100(){
	int frt=0,ans=0;
	fep(i,0,s.size()){
		if(s[i]=='1'){frt=1;continue;}
		if(s[i]=='0'&&frt==0)continue;
		if(s[i]==s[i-1]&&s[i-1]!=s[i-2]&&s[i]=='0')ans++;
	}
	print(ans);
}
void solve101(){
	int ans=0;
	fep(i,1,s.size()-1){
		if(s[i-1]=='1'&&s[i]=='0'&&s[i+1]=='1')ans++;
	}
	print(ans/2+ans%2);
}
void solve111(){
	int cnt0=0,cnt1=0,ans=0;
	vector<int>pl,x;
	fep(i,0,s.size()){
		if(s[i]=='0')cnt0++;
		if(s[i]=='1')cnt1++;
	}
	if(cnt1>cnt0*2+2)print(-1),exit(0);
	fep(i,0,s.size()){
		if(s[i]=='0')pl.push_back(i);
	}
	pl.push_back(s.size());
	int num0=0,num1=0;
	if(s[0]=='0')num0++;
	x.push_back(pl[0]);
	fep(i,1,pl.size()){
		int l=pl[i-1],r=pl[i];
		x.push_back(r-l-1);
		if(r-l-1==0)num0++;
		if(r-l-1==1)num1++;
	}
	fep(i,0,x.size()){
		if(x[i]>2){
			int use0=(x[i]-2)/2;
			int use1=x[i]%2;
			if(num0>=use0){
				ans+=use0;
				num0-=use0;
			}
			else{
				ans+=num0;
				use0-=num0;
				num0=0;
				use1+=use0*2;
			}
			ans+=use1;
			num1-=use1;
		}
	}
	print(ans);
}
signed main(){
	read(s,t);
	if(t[0]=='0'){
		fep(i,0,t.size())t[i]='1'+'0'-t[i];
		fep(i,0,s.size())s[i]='1'+'0'-s[i];
	}
	if(t=="110"){
		t="100";reverse(s.begin(),s.end());
		fep(i,0,s.size())s[i]='1'+'0'-s[i];
	}
	if(t=="1")solve1();//
	if(t=="10")solve10();//
	if(t=="11")solve11();//
	if(t=="100")solve100();//
	if(t=="101")solve101();//
	if(t=="111")solve111();//
} 
```
