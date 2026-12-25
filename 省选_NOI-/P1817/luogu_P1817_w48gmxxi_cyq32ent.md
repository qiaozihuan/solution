目前为止，这个题解区还没有一篇正解。笔者认为，这道题的真正难度评级为黑。下面我们使用轮廓线 DP 解决这个问题。

我们这样设计轮廓线状态：$(b,w,p,s)$，其中 $b,w\in\{0,1\}$ 分别表示当前是否有贴边的黑、白格子，$p$ 为一个二进制数，表示轮廓线上的颜色，$s$ 表示每个格子所属的连通块编号，连通块编号按照它第一次出现的位置的顺序排序。例如，如果轮廓线的颜色为 $\{0,1,1,0,0,1,1\}$，其中第 $1$ 个 $0$ 和第 $2$ 个 $0$ 联通，第 $1$ 个 $1$ 和第 $4$ 个联通，那么 $s$ 为 $\{1,2,3,1,4,5,2\}$。我们可以预处理出所有可能的 $s$，然后用状态编号指代 $s$。如果我们进行一些查询，就会知道 $s$ 的总数是 [A000110](https://oeis.org/A000110)，即贝尔数。

下面考虑如何转移。不难发现，我们只需要枚举当前格子涂黑还是涂白即可。事实上，更重要的是决定当前格子能不能涂和上面格子不同的颜色。（因为相同的颜色显然可以涂）现在考虑什么时候不合法。如果我们当前的涂色方案掩埋了这个格子正上方的连通块，那么这种方案是不是不合法的呢？容易发现，如果这个格子正上方的连通块是唯一的异色连通块，而且这个连通块已经触碰到了边界，那么这是合法的。相应地，如果整个轮廓线的颜色都是相同的，而且另一种颜色却已经触碰到了边界，说明另一种颜色已经被掩埋掉了，那么此时这里只能填同色了。

下面计算总复杂度。不妨令 $N\leq M$（因为如果 $N>M$ 的话可以交换一下），那么算上预处理（我们可以通过枚举所有可能的 $s$ 然后判断合法性）后，复杂度为 $\mathcal O(N^NN+2^NB_NNM)$，其中 $B_N$ 为贝尔数。由于 $B_7=877$，复杂度可以接受。


```cpp
#include<bits/stdc++.h>
using namespace std;
int N,M,_,states[900],m;
long long f[2][2][2][130][900],ans;
map<int,int>S;//status to number 0b 1w b w 
int sl(int x){
//	cout<<"Standardlizing "<<x<<endl;
	int f[10];memset(f,-1,sizeof f);int cnt=0;
	for(int i=0;i<M;i++){
		int now=(x>>(i*3))&7;
		if(!~f[now])f[now]=cnt++;
	}for(int i=0;i<M;i++){
		int mask=7<<(i*3),now=(x>>(i*3))&7,m2=f[now]<<(i*3);
		mask=~mask;x=(x&mask)|m2;
	}
//	cout<<" to "<<x<<endl;
	return x;
}
int main(){
	cin>>N>>M;if(N<M)swap(N,M);
	if(M==1){
		cout<<(N-1)*2<<endl;
		return 0;
	}
	for(int i=0;i<(1<<(M*3));i++){
		int f[10],flg=0,num=-1;
		for(int j=0;j<M;j++)f[j]=(i>>(j*3))&7;
		for(int j=0;j<M;j++)if(f[j]>=M)flg=1;
		for(int j=0;j<M;j++){
			if(f[j]>num+1)flg=1;
			num=max(num,f[j]);
		}if(!flg)states[++m]=i,S[i]=m;
	}for(int i=1;i<=m;i++){
		int flg=0,f_[10];
		for(int k=0;k<M;k++)f_[k]=(states[i]>>(k*3))&7;
		for(int k=1;k<M;k++)if(f_[k]<f_[k-1])flg=1;
		if(!flg){
			int p=0,mask=(1<<M)-1;
			for(int k=1;k<M;k++){
				int bit=(p>>(k-1))&1;
				if(f_[k]>f_[k-1])bit^=1;
				p|=(bit<<k);
			}if(p==0)f[_][1][0][p][i]=f[_][0][1][(~p)&mask][i]=1;
			else f[_][1][1][p][i]=f[_][1][1][(~p)&mask][i]=1;
		}
	}for(int i=2;i<=N;i++)for(int j=0;j<M;j++){
		_^=1;
		memset(f[_],0,sizeof f[_]);
		for(int b=0;b<2;b++)for(int w=0;w<2;w++)for(int p=0;p<(1<<M);p++)for(int s=1;s<=m;s++)if(f[_^1][b][w][p][s]){
			int state=states[s],flg=0,onlybit=1,cancover=0,cantdif=0;
			for(int o=0;o<M;o++)if(o!=j){
				if(((state>>(o*3))&7)==((state>>(j*3))&7))flg=1;
				if(((p>>o)&1)==((p>>j)&1))onlybit=0;
			}
			if((p>>j)&1)cancover=(w&&onlybit);
			else cancover=(b&&onlybit);
			cantdif=(p==0||p==(1<<M)-1);
			if((p>>j)&1)cantdif=(b&&cantdif);
			else cantdif=(w&&cantdif);
			int nb,nw;
			if((p>>j)&1)nb=b,nw=w|(i==N||j==0||j==M-1);
			else nw=w,nb=b|(i==N||j==0||j==M-1);
			if(j==0||(((p>>j)&1)!=((p>>(j-1))&1)))f[_][nb][nw][p][s]+=f[_^1][b][w][p][s];
			else{
				int nstate=state;
				for(int o=0;o<M;o++)if(((state>>(o*3))&7)==((state>>(j*3))&7)){
					int mask=7<<(o*3),bit=(state>>((j-1)*3))&7;
					bit=bit<<(o*3),mask=~mask;
					nstate=(nstate&mask)|bit;
				}f[_][nb][nw][p][S[sl(nstate)]]+=f[_^1][b][w][p][s];
			}
			if((flg&&!cantdif)||cancover){
				if((p>>j)&1)nw=w,nb=b|(i==N||j==0||j==M-1);
				else nb=b,nw=w|(i==N||j==0||j==M-1);
				int nstate=state,np=p;
				int mask=7<<(j*3),bit;
				if(j==0||(((p>>j)&1)==((p>>(j-1))&1)))bit=M;
				else bit=(state>>((j-1)*3))&7;
				mask=~mask,bit=bit<<(j*3);
				nstate=(nstate&mask)|bit;
				np^=(1<<j);
				f[_][nb][nw][np][S[sl(nstate)]]+=f[_^1][b][w][p][s];
			}
		}
	}
	for(int i=0;i<(1<<M);i++){
		int state=0;
		for(int j=0;j<M;j++)if((i>>j)&1)state|=(1<<(j*3));
		ans+=f[_][1][1][i][S[sl(state)]];
	}cout<<ans<<endl;
	return 0;
}
```
