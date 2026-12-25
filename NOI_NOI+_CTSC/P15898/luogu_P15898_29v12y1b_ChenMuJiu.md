这也是个神题。

首先，一个 $4\times 4$ 的方阵，每一行每一列都恰好包含 $0,1,2,3$ 一次，这样的方阵被叫做四阶拉丁方。而我们知道四阶拉丁方只有 $576$ 个，因此可以预处理出所有可能的拉丁方。

然后我们令 $X=-1,G=0,L=1,M=2,S=3$，将给出的排列和每一个拉丁方求出最大的相同位置集合 $S$，则当剩余有水果的位置为 $S$ 的子集时，就可以推导出这个拉丁方。

利用 $cnt_S$ 统计最大相同位置集合为 $S$ 的拉丁方数量，最后做一遍 SOS DP 就可以得到每一个子集 $S$ 可以推出多少种完整的拉丁方，这样就解决了第一个限制。

然后开始 dp，定义 $f_{S}$ 表示当前还剩下 $S$ 这个位置集合的水果，分别记录 $win$ 表示当前操作者可不可以拿到最后一个水果，$x$ 表示当前操作者用最优操作得到的水果数，$y$ 则表示另一个操作者得到的水果数。

考虑转移，枚举拿走 $p$ 上的水果，要求 $cnt_{S/\set p}=1$，则可以得到一个三元组 $(win,x,y)$，这个状态是对另一人而言的，所以将 $win$ 取反，然后将 $x,y$ 互换，再将 $x$ 增加一，能拿到最后一个水果的结果比不能拿到最后一个水果的结果优秀，都能拿到最后一个水果的结果里，$x$ 更大的优，都不能拿到最后一个水果的结果里，$y$ 更小的优。

则最后的时间复杂度是 $O(n2^n)$ 的，$n=16$。

```c++
int idx[130];

char c[4][15];
int cnt[1<<16];

int num;
ull Latin[605];
namespace GenerateLatin{
int a[4][4];
bool row[4][4],line[4][4];
void dfs(int pos){
	if(pos==16){
		unsigned long long hsh=0;
		for(int i=0;i<4;i++)
			for(int j=0;j<4;j++)
				hsh=hsh*4+a[i][j];
		Latin[++num]=hsh;
		return ;
	}
	int x=pos>>2,y=pos&3;
	for(int i=0;i<4;i++){
		if(row[x][i]||line[y][i])continue;
		a[x][y]=i;
		row[x][i]=line[y][i]=1;
		dfs(pos+1);
		row[x][i]=line[y][i]=0;
	}
} 
void work(){
	dfs(0);
}	
}
int a[4][4];
void rehash(ull hsh){
	for(int i=3;i>=0;i--){
		for(int j=3;j>=0;j--){
			a[i][j]=hsh&3;
			hsh>>=2;
		}
	}
}
struct Node{
	bool win;
	int x,y;
};
Node f[1<<16];
bool vis[1<<16];
Node dfs(int S){
	if(vis[S])return f[S];
	vis[S]=1;
	
	int next=0;
	Node res;
	for(int i=0;i<16;i++){
		if((~S>>i)&1)continue;
		if(cnt[S^1<<i]>1)continue;
		next++;
		Node tmp=dfs(S^1<<i);
		tmp.win^=1;
		swap(tmp.x,tmp.y);
		tmp.x++;
		if(next==1)res=tmp;
		else if(!res.win&&tmp.win)res=tmp;
		else if(res.win&&tmp.win&&res.x<tmp.x)res=tmp;
		else if(!res.win&&!tmp.win&&res.y>tmp.y)res=tmp;
	}
	if(!next)f[S]={0,0,0};
	else f[S]=res;
	return f[S];
}
signed main(){
	idx['X']=-1;
	idx['G']=0;
	idx['L']=1;
	idx['M']=2;
	idx['S']=3;
	
	GenerateLatin::work(); 
	
	int t;
	read(t);
	while(t--){
		for(int i=0;i<4;i++)
			scanf("%s",c[i]);
		memset(cnt,0,sizeof(cnt));
		for(int t=1;t<=num;t++){
			rehash(Latin[t]);
			int st=0;
			for(int i=0;i<4;i++){
				for(int j=0;j<4;j++){
					int x=i*4+j;
					if(idx[c[i][j]]==a[i][j])
						st|=1<<x;
				}
			}
			cnt[st]++;
		}
		for(int k=1;k<(1<<16);k<<=1)
			for(int i=0;i<(1<<16);i++)
				if(i&k)cnt[i-k]+=cnt[i];
		
		int S=0;
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				int x=i*4+j;
				if(~idx[c[i][j]])
					S|=1<<x;
			}
		}
		
		if(cnt[S]>1){
			int ans=0;
			while(S){
				if(S&1)ans++;
				S>>=1;
			}
			write(ans),Nxt;
			continue;
		}
		
		memset(vis,0,sizeof(vis));
		Node res=dfs(S);
		int ans=0;
		while(S){
			if(S&1)ans++;
			S>>=1;
		}
		write(ans-res.x-res.y),Nxt;
	}
}
```
