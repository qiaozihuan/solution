位距了位距了。。。

若两个点的坐标分别为 $(x_1,y_1),(x_2,y_2)$，则当 $(x_1-x_2)^2+(y_1-y_2)^2=1$ 的时候两个点距离为 $1$。

我们考虑找到一组 $a^2+b^2=c$，则 $\left(\frac{a}{\sqrt{c}}\right)^2+\left(\frac{b}{\sqrt{c}}\right)^2=1$。那么以 $\frac{1}{\sqrt{c}}$ 为单位长度，若两个点之间横纵坐标差的绝对值刚好是 $a,b$，那么它们的距离就是 $1$。

如果对于一个 $c$，有很多解 $a^2+b^2=c$ 的话，那么就有很多种步长 $(a,b)$ 是合法的。那么我们找一个有解情况尽可能多的 $c$，求出所有合法步长 $(a,b)$，给这些点全塞到一个很大的单位长度为 $\frac{1}{\sqrt{c}}$ 的矩阵里，再每次删掉度数最小的点直到剩下 $n$ 个点即可。

人类智慧一下，选 $c=325$，矩阵大小为 $160\times 160$ 是合适的。每日 $325$ 大学习！！！！

直接求解我不确定能不能过，反正删点过程和 $n$ 没关系，直接维护整个惰性删除过程，对于每次询问，输出最后 $n$ 个被删掉的点即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=170;

namespace IO{
	const static int _M=1e6+5,_K=2e6+5;
	char ibuf[_K],obuf[_K],_st[_K],*p1(0),*p2(0);
	static int _cnt=0,_top=0;
	inline void flush(){return fwrite(obuf,1,_cnt,stdout),_cnt=0,void();}
	struct AutoFlush{~AutoFlush(){flush();}}flusher;
	inline char gc(){return (p1==p2&&(p2=(p1=ibuf)+fread(ibuf,1,_K,stdin),p1==p2)?EOF:*p1++);}
	template<typename T>inline void read(T&x){
		x=0;char c;bool f=0;
		do{c=gc();if(c=='-') f=1;}while(c<48);do{x=(x<<3)+(x<<1)+(c^48);c=gc();}while(c>=48);
		return(f?x=~x+1,void():void()),void();
	}
	template<typename T>inline void readmod(T&x,ll mod){
		x=0;char c;
		do{c=gc();}while(c<48);do{x=((x<<3)+(x<<1)+(c^48))%mod;c=gc();}while(c>=48);
		return;
	}
	inline void pc(char c){obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	inline void ps(string s){for(auto c:s)obuf[_cnt++]=c;if(_cnt>=_M)flush();return;}
	template<typename T>inline void write(T x,char c='\0'){
		if(x<0) pc('-'),x=-x;
		do{_st[++_top]=(x%10)|48;}while(x/=10);while(_top)pc(_st[_top--]);
		return(c?pc(c):void()),void();
	}
}using namespace IO;

vector<pair<ll,ll> > houxuan;

inline void init(){
	
	for(int i=-18;i<=18;i++) for(int j=-18;j<=18;j++) if(i*i+j*j==325) houxuan.push_back({i,j});
	return;
}

ll T,n,deg[N][N];
bool rmv[N][N];

int main(){
	
	ll K=roundl(1e13L/sqrtl(325.0L));
	
	init();
	
	vector<tuple<ll,ll,ll> > vec;
	for(int i=0;i<=160;i++) for(int j=0;j<=160;j++){
		
		ll Deg=0;
		for(auto [x,y]:houxuan){
			
			ll nx=i+x,ny=j+y;
			if(nx>=0&&nx<=120&&ny>=0&&ny<=120) Deg++;
		}
		
		deg[i][j]=Deg;
	}
	
	priority_queue<tuple<ll,ll,ll>,vector<tuple<ll,ll,ll> >,greater<> > pq;
	
	for(int i=0;i<=160;i++) for(int j=0;j<=160;j++) pq.push({deg[i][j],i,j});
	
	vector<pair<ll,ll> > del;
	while(!pq.empty()){
		
		auto [d,i,j]=pq.top();pq.pop();
		if(rmv[i][j]) continue;
		if(d!=deg[i][j]) continue;
		
		rmv[i][j]=true;
		del.push_back({i,j});
		for(auto [dx,dy]:houxuan){
			
			ll ni=i+dx,nj=j+dy;
			if(ni>=0&&ni<=160&&nj>=0&&nj<=160&&!rmv[ni][nj]){
				
				deg[ni][nj]--;
				pq.push({deg[ni][nj],ni,nj});
			}
		}
	}
	
	reverse(del.begin(),del.end());
	
	cin>>T;
	while(T--){
		
		cin>>n;
		ll cnt=0;
		
		for(auto [x,y]:del){
			
			cout<<x*K<<' '<<y*K<<'\n';
			
			cnt++;
			if(cnt==n) break;
		}
	}
	
	return 0;
}
```
