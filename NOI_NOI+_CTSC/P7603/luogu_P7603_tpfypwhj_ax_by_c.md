折半警报器模板题，有更高妙的二进制警报器，然而我不会。/ll

相当于每次给出 $c\le 6$ 个位置问它们从现在开始增加量首次达到某个数的时刻。

注意到 $\sum_{x\in S}a_x\ge y$ 的必要但不充分条件是 $\max a_x\ge \frac{y}{\lvert S\rvert}$。

于是每次操作可以把触发这个条件的阈值放到对应位置的 set 中，每次加的时候把 set 里面被触发的阈值对应条件拿出来暴力判断，如果不合法要重新加进去。

那么每个条件会被判断 $O(\log_{\frac{c}{c-1}}y)$ 次，时间复杂度 $O(mc\log_{\frac{c}{c-1}}y\log m)$。

卡常：

- 快速 IO。

- 实测本题中最好的实现方式不是 set 而是用堆，要对每个数据维护一个时间维度来判断是否合法，时间复杂度会变成 $O(mc\log_{\frac{c}{c-1}}y\log(m\log_{\frac{c}{c-1}}y))$ 但是确实跑得快。

  

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
const int MB=1<<20;
struct FastIO{
	char ib[MB+100],*p,*q;
	char ob[MB+100],*r,stk[128];
	int tp;
	FastIO(){p=q=ib,r=ob,tp=0;}
	~FastIO(){fwrite(ob,1,r-ob,stdout);}
	char read_char(){
		if(p==q){
			p=ib,q=ib+fread(ib,1,MB,stdin);
			if(p==q)return 0;
		}
		return *p++;
	}
	template<typename T>
	void read_int(T& x){
		char c=read_char(),l=0;
		for(x=0;!isdigit(c);c=read_char())l=c;
		for(;isdigit(c);c=read_char())x=x*10-'0'+c;
		if(l=='-')x=-x;
	}
	void write_char(char c){
		if(r-ob==MB)r=ob,fwrite(ob,1,MB,stdout);
		*r++=c;
	}
	template<typename T>
	void write_int(T x){
		if(x<0)write_char('-'),x=-x;
		do stk[++tp]=x%10+'0';
		while(x/=10);
		while(tp)write_char(stk[tp--]);
	}
}IO;
typedef long long ll;
const int N=1e5+5;
const int M=10;
bool mk[N];
int p[N],pc,ps[N][M],cc[N];
void Init(int n){
	mk[1]=1;
	for(int i=2;i<=n;i++){
		if(!mk[i])p[++pc]=i;
		for(int j=1;j<=pc&&i*p[j]<=n;j++){
			mk[i*p[j]]=1;
			if(i%p[j]==0)break;
		}
	}
	for(int i=1;i<=pc;i++)for(int j=p[i];j<=n;j+=p[i])ps[j][++cc[j]]=p[i];
}
ll ceildiv(ll x,ll y){
	return x/y+bool(x%y);
}
int n,m,xxs[N];
ll a[N],w[N];
vector<int>zs,ans;
int tt[N];
struct node{
	ll val;
	int id,t_;
	bool operator < (const node &b)const{
		return val>b.val;
	}
};
priority_queue<node>g[N];
void ins(int idx,ll sum){
	tt[idx]++;
	for(int i=1,it=ps[xxs[idx]][i];i<=cc[xxs[idx]];i++,it=ps[xxs[idx]][i])g[it].push({a[it]+ceildiv(w[idx]-sum,cc[xxs[idx]]),idx,tt[idx]});
}
void main(){
	IO.read_int(n),IO.read_int(m);
	Init(n);
	ll y;
	for(int i=1,lst=0,idx=0,op,x;i<=m;i++){
		IO.read_int(op),IO.read_int(x),IO.read_int(y),y^=lst;
		if(op==0){
			ans.clear();
			for(auto it:zs)ans.push_back(it);
			zs.clear();
			for(int i=1,it=ps[x][i];i<=cc[x];i++,it=ps[x][i])a[it]+=y;
			for(int i=1,it=ps[x][i];i<=cc[x];i++,it=ps[x][i]){
				while(g[it].size()&&a[it]>=g[it].top().val){
					auto tmp=g[it].top();
					g[it].pop();
					if(tt[tmp.id]>tmp.t_)continue;
					ll sum=0;
					for(int i=1,it=ps[xxs[tmp.id]][i];i<=cc[xxs[tmp.id]];i++,it=ps[xxs[tmp.id]][i])sum+=a[it];
					if(sum>=w[tmp.id]){
						ans.push_back(tmp.id);
						tt[tmp.id]++;
					}
					else{
						tt[tmp.id]++;
						for(int i=1,cit=ps[xxs[tmp.id]][i];i<=cc[xxs[tmp.id]];i++,cit=ps[xxs[tmp.id]][i])g[cit].push({a[cit]+ceildiv(w[tmp.id]-sum,cc[xxs[tmp.id]]),tmp.id,tt[tmp.id]});
					}
				}
			}
			IO.write_int(lst=ans.size()),IO.write_char(' ');
			sort(ans.begin(),ans.end());
			for(auto it:ans)IO.write_int(it),IO.write_char(' ');
			IO.write_char('\n');
		}
		if(op==1){
			idx++,xxs[idx]=x;
			ll sum=0;
			for(int i=1,it=ps[x][i];i<=cc[x];i++,it=ps[x][i])sum+=a[it];
			if(!y){
				zs.push_back(idx);
				continue;
			}
			w[idx]=sum+y;
			ins(idx,sum);
		}
	}
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```
