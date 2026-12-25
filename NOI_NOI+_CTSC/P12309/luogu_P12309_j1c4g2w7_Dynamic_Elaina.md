根本就没有这样的 T3。模拟赛里还是加强版。

> 你都出网络流了那这把给了。

所以我学了 Hall 定理的做法。

## 正文

开题感觉像模拟，但读着读着不难猜到我们依靠已知信息模拟未必能剔除掉所有不合法的操作。因为很有可能虽然这些牌换来换去很对但实际上根本没有初始局面能支持这些活动。

显然合法性对操作前缀长度具有单调性，使用二分答案简化为可行性判断。

所以题目就分为了两大部分：模拟与尝试寻找合法初始局面。

~~我不会第二部分所以场上疯狂塞乱七八糟的特判成功获得 15pts。~~

模拟不必多说。我们需要检测的情况是那些未知的牌，模拟的时候把已知牌从每个人的初始可选集合中剔除，并记录下每个人对哪些花色有“至少需要一张该花色的牌”的限制，以及不能有哪些牌的限制。

接下来对初始局面进行一个图论建模。左边的点是每个人去除掉已知牌后还剩下的位置，右边是未知牌。

对于“至少”的限制，我们把每个人的自由位里面分离出一部分点只能跟对应花色的点连边。这样的点对于每人每花色最多只有一个。

那么问题转化为在这样特殊的图之下是否存在二分图完美匹配。

我们使用 Hall 定理。设左任意点集为 $X$，$N(X)$ 是右侧所有至少存在一条边与 $X$ 点集相连的点。给 Hall 定理移项得到：

$$
\max_{X\subseteq L}(|X|-|N(X)|)\le 0
$$

所以目标是找到 $X$ 使得 $|X|-|N(X)|$ 最大。

我们发现同一个人的自由位置能连的点是一样的，如果我们选了其中一个自由位置，把其他自由位置选进来不会使得 $|N(X)|$ 更大，所以不劣。所以我们选的时候对同一个人的自由位置要么全都选要么全都不选。这直接枚举就好了，反正只有 $4$ 个人而已。

既然已经这样拆分了，我们将自由位置在式子中的贡献分离出来，枚举花色 $S$，求和的每一项形如（专用位置-被当前自由位集合和该花色专用位子集共同连到的未知牌），再套一层枚举可用专用位置的子集，别忘了加上自由位置的贡献，由于求和每项独立直接取最大值合法判断即可。

似乎形式化写成式子更加难以阅读，看代码即可。

感觉写模拟维护的东西越少越好。

时间复杂度 $O((q+256S)\log q)$（本题 $S=8$）。

```c++
#include<bits/stdc++.h>
//#define int long long
//#define MOD (1000000007)
#define debug cout<<"debug"<<endl;
#define endl '\n'
#define debug_endl cout<<endl;
//#define eps (1e-6)
using namespace std;
const int MAXS=256;
const int MAXQ=1e5+10;
struct OPT{
	int type,x,y,s,k,ans;
};
int T,S,q;
OPT opts[MAXQ];
int pos[MAXS][4];//-1:没有 0~3:人 4:删了
int canlk[MAXS][4];//(s,k)能匹配的玩家掩码
int lim[MAXS];//对花色s有至少限制的玩家掩码
int b[4];//玩家i还剩下的自由位置数量
int cnt[MAXS][16];//花色为s的牌在选择玩家集合为P时有多少牌是可以被连的
int free_pos[4];//玩家i的自由位置数量
bool check_lim(int s,int k,int x){//试探能不能把(s,k)塞给x的初始局面
	if(!((canlk[s][k]>>x)&1))return false;
	--b[x];
	if(b[x]<0) return false;
	lim[s]&=(~(1<<x));//已知s,k初始就在x这里，那么它满足了至少限制又是个确定的牌，取消限制
	pos[s][k]=x;
	return true;
}
bool check_hall(){
	for(int s=0;s<S;++s)
		for(int P=0;P<16;++P)
			cnt[s][P]=0;
	for(int x=0;x<4;++x){
		int tmp=0;
		for(int s=0;s<S;++s){
			if((lim[s]>>x)&1){
				++tmp;
			}
		}
		free_pos[x]=b[x]-tmp;
		if(free_pos[x]<0) return false;//自由位置根本不够划为专用
	}
	for(int s=0;s<S;++s){
		for(int P=0;P<16;++P){
			for(int k=0;k<4;++k){
				if(pos[s][k]==-1&&(canlk[s][k]&P)){//(s,k)对于左点集P有边，只统计未知牌
					++cnt[s][P];
				}
			}
		}
	}
	for(int P=0;P<16;++P){
		int sum=0;
		for(int i=0;i<4;++i){
			if((P>>i)&1) sum+=free_pos[i];
		}
		for(int s=0;s<S;++s){
			int maxw=INT32_MIN;
			for(int v=lim[s];;v=(v-1)&lim[s]){//枚举存在s专用位置的玩家子集
				maxw=max(maxw,__builtin_popcount(v)-cnt[s][P|v]);
				if(!v) break;
			}
			sum+=maxw;
		}
		if(sum>0) return false;
	}
	return true;
}
bool check(int mid){
	for(int i=0;i<S;++i){
		lim[i]=0;
		for(int j=0;j<4;++j){
			pos[i][j]=-1;
			canlk[i][j]=(1<<4)-1;
		}
	}
	for(int i=0;i<4;++i) b[i]=S;
	for(int i=1;i<=mid;++i){
		if(opts[i].type==1){
			int x=opts[i].x,y=opts[i].y,s=opts[i].s,k=opts[i].k;
			if(pos[s][k]==4) return false;//删除了s花色自然都不存在
			bool flag1=false,flag2=false;
			for(int j=0;j<4;++j){
				if(pos[s][j]==x) flag1=true;
				if(pos[s][j]==-1) flag2=true;
			}
			if(!flag1&&flag2) lim[s]|=(1<<x);
			else if(!flag1&&!flag2) return false;//x不可能有s
			if(opts[i].ans==1){
				if(pos[s][k]==-1&&!check_lim(s,k,y))return false;
				else if(pos[s][k]!=-1&&pos[s][k]!=y) return false;
				pos[s][k]=x;
			}
			else{
				if(pos[s][k]==y) return false;
				else if(pos[s][k]==-1){
					canlk[s][k]&=(~(1<<y));//(s,k)不能连y
					if(!canlk[s][k]) return false;//(s,k)根本没地方连
				}
			}
		}
		else{
			int s=opts[i].s,x=opts[i].x;
			if(pos[s][0]==4) return false;
			for(int k=0;k<4;++k){
				if(pos[s][k]==-1){
					if(!check_lim(s,k,x)) return false;
				}
				else if(pos[s][k]!=x) return false;
				pos[s][k]=4;
			}
		}
	}
	return check_hall();
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
// 	freopen("quartet.in","r",stdin);
//	freopen("quartet.out","w",stdout);
	T=1;
	while(T--){
		S=8;
		cin>>q;
		for(int i=1;i<=q;++i){
			int x;
			char opt;
			cin>>x>>opt;
			if(opt=='A'){
				int y;
				string tmp,tmp2;
				cin>>y>>tmp>>tmp2;
				--x,--y;
				opts[i]={1,x,y,tmp[0]-'1',tmp[1]-'A',tmp2=="yes"?1:-1};
			}
			else{
				int s;
				cin>>s;
				--s,--x;
				opts[i]={2,x,0,s,0,0};
			}
		}
		int l=1,r=q,ans=0;
		while(l<=r){
			int mid=(l+r)>>1;
			if(check(mid)){
				l=mid+1;
				ans=mid;
			}
			else{
				r=mid-1;
			}
		}
		if(ans==q) cout<<"yes"<<endl;
		else cout<<"no"<<endl<<ans+1<<endl;
	} 
	return 0;
}
```

![](https://cdn.luogu.com.cn/upload/image_hosting/f7untfhr.webp)
