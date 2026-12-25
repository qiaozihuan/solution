给一个不一样的做法，没有交换维度。

先把正数时间杀掉：把区间改成左闭右开即可。接下来认为可以只待一瞬间。

有基于值域的做法：$f_{1/2,0/1,t}$ 代表当前是时间 $t$，位于哪一个教室，另一个教室这个时间放的幻灯片是否观看，能看的最多幻灯片数量。转移就等待一秒或者去另一个教室。

值域变大后显然不能记录所有时间点。我们来观察性质。

结论 $1$：行动形如若干次在**一个幻灯片开始播放时连续换教室若干次**的行动。

证明 $1$：显然一次连续换教室开始时间越早越好。

结论 $2$：一次连续换教室一定看两个教室各一段**连续的幻灯片**。

证明 $2$：一次跳过去没看到东西不如不跳，有幻灯片被跳过去了也不如不跳。

结论 $3$：换到**对面之前看过的幻灯片**不如不跳。

证明 $3$：如果跳了之前没必要跳到这个幻灯片。

然后上文的 dp 只需要记录每个起始点即可，注意多开一个区间 $[0,1)$。

每次枚举连续跳几步即可做到 $O(n^2)$。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define GP pair<int,int>
#define MP make_pair 
using namespace std;int read();
const int N=300005,M=20; 
int n[2],K,res,f[2][2][N];GP e[2][N],fp[N*2];
void upd(int x,int y,int z,int w){
res=max(res,w);
	f[x][y][z]=max(f[x][y][z],w);}
bool cmp(GP i,GP j){
	return e[i.first][i.second]<e[j.first][j.second];}
signed main(){
	//freopen("class.in","r",stdin);
	//freopen("class.out","w",stdout);
	n[0]=read();n[1]=read();K=read();
	for(int o=0;o<2;o++){
		for(int i=1;i<=n[o];i++){
			int x=read();e[o][i]=MP(x,read());}
		sort(e[o]+1,e[o]+1+n[o]);
	}
	memset(f,-0x3f,sizeof(f));
	e[1][0]=MP(-1,0);
	e[0][0]=MP(-1,0),f[0][0][0]=0;
	int fls=0;
	for(int i=0;i<=n[0];i++) fp[++fls]=MP(0,i);
	for(int i=0;i<=n[1];i++) fp[++fls]=MP(1,i);
  //按时间戳排序
	sort(fp+1,fp+1+fls,cmp);
	e[0][0]=MP(0,1);
	for(int I=1;I<=fls;I++){
		int o=fp[I].first,i=fp[I].second;
		for(int fl=0;fl<2;fl++){
			int lsw=f[o][fl][i];
			if(lsw<0){continue;}res=max(res,lsw); 
			
			int nw=e[o][i].first;
			
			int id=lower_bound(e[o^1]+1,e[o^1]+1+n[o^1],MP(nw+1,0ll))-e[o^1]-1;
			int pl=e[o^1][id].first,pr=e[o^1][id].second;
			if(i<n[o]){upd(o,fl&&(pr>e[o][i+1].first),i+1,lsw+1);}
      //结论三
			if(fl&&pr>nw+K){continue;}
			id=lower_bound(e[o^1]+1,e[o^1]+1+n[o^1],MP(nw+K,0ll))-e[o^1];
			while(e[o^1][id-1].second>nw+K) id--;
			
			array<int,2> ps;
			ps[o]=i+1,ps[o^1]=id;
			int rd=o;
      //连续跳 结论1
			while(1){
				rd^=1,nw+=K,lsw++;
				int j=ps[rd]++;
				if(j>n[rd]) break;
				int nl=e[rd][j].first,nr=e[rd][j].second;
				//结论2
        //转移要等到下一个起始点
        //记得勤更新答案
        if(nr<=nw){break;}
				if(nl<=nw){
					res=max(res,lsw);
					if(j<n[rd]) upd(rd,e[rd][j+1].first<e[rd^1][ps[rd^1]-1].second,j+1,lsw+1);
				}else{
					upd(rd,e[rd][j].first<e[rd^1][ps[rd^1]-1].second,j,lsw);
					break;
				}
			}
		}
	}printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0,Cf=1;char Cr=' ';
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-Cf;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+(Cr-'0');Cr=getchar();}
	return Ca*Cf;
}
```
::::

考虑加速。

状态的第二维的作用仅有限制起跳，这要求对面区间至少延伸到起点后 $K$ 的位置。

容易发现在跳的过程中如果出现了一次这样的情况，那么最多再跳一次。

于是每次跳的前面多次都只需要转移到第二维是 $0$ 的位置。

于是对每个起点直接二分最多能跳多少次，贡献形式是区间以 $2$ 为等差数列取 $\max$，set 维护即可。

写起来可能比较麻烦。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define GP pair<int,int>
#define MP make_pair 
using namespace std;int read();
const int N=300005,M=20; 
int n[2],K,res,f[2][2][N];GP e[2][N],fp[N*2];
void upd(int x,int y,int z,int w){
	if(z>n[x]){return;}res=max(res,w);
	f[x][y][z]=max(f[x][y][z],w);}
bool cmp(GP i,GP j){
	return e[i.first][i.second]<e[j.first][j.second];}
vector<int> ad[2][N],er[2][N];multiset<int> s[2];
int ql[2][M][N],qr[2][M][N],lg[N];
int Min(int o,int l,int r){
	int gl=lg[r-l+1];
	return min(qr[o][gl][l],qr[o][gl][r-(1<<gl)+1]);
}
int Max(int o,int l,int r){
	int gl=lg[r-l+1];
	return max(ql[o][gl][l],ql[o][gl][r-(1<<gl)+1]);
}
void upd2(int x,int y,int zl,int zr,int sw){
//	cout<<x<<" "<<zl<<' '<<zr<<'\n';
	ad[x][zl].emplace_back(sw-zl*2);
	if(zr>=n[x]) return;
	er[x][zr+1].emplace_back(sw-zl*2);
}
signed main(){
	//freopen("class.in","r",stdin);
	//freopen("class.out","w",stdout);
	n[0]=read();n[1]=read();K=read();
	for(int i=2;i<N-1;i++) lg[i]=lg[i>>1]+1;
	for(int o=0;o<2;o++){
		for(int i=1;i<=n[o];i++){
			int x=read();e[o][i]=MP(x,read());}
		sort(e[o]+1,e[o]+1+n[o]);
		for(int i=1;i<=n[o];i++){
			ql[o][0][i]=e[o][i].first-i*K*2;
			qr[o][0][i]=e[o][i].second-i*K*2;
		}
		for(int i=1;i<M;i++) for(int j=1;j+(1<<i)-1<=n[o];j++){
			ql[o][i][j]=max(ql[o][i-1][j],ql[o][i-1][j+(1<<(i-1))]);
			qr[o][i][j]=min(qr[o][i-1][j],qr[o][i-1][j+(1<<(i-1))]);
		}
	}
	memset(f,-0x3f,sizeof(f));
	e[1][0]=MP(-1,0);
	e[0][0]=MP(-1,0),f[0][0][0]=0;
	int fls=0;
	for(int i=0;i<=n[0];i++) fp[++fls]=MP(0,i);
	for(int i=0;i<=n[1];i++) fp[++fls]=MP(1,i);
	sort(fp+1,fp+1+fls,cmp);
	e[0][0]=MP(0,1);
	for(int I=1;I<=fls;I++){
		int o=fp[I].first,i=fp[I].second;
	//	cout<<o<<' '<<i<<endl; 
		for(auto j:ad[o][i]){s[o].insert(j);}
		for(auto j:er[o][i]){s[o].erase(s[o].find(j)); }
	//	cout<<s[o].size()<<endl;
		if(s[o].size()){
			auto it=s[o].end();
			--it;upd(o,0,i,(*it)+i*2);
		}
	//	cout<<o<<' '<<i<<endl; 
		for(int fl=0;fl<2;fl++){
			int lsw=f[o][fl][i];
			if(lsw<0){continue;}res=max(res,lsw); 
		//	cout<<"solve: "<<o<<' '<<i<<' '<<fl<<'='<<lsw<<'\n';
			
			int nw=e[o][i].first;
			
			int id=lower_bound(e[o^1]+1,e[o^1]+1+n[o^1],MP(nw+1,0ll))-e[o^1]-1;
			int pl=e[o^1][id].first,pr=e[o^1][id].second;
			if(i<n[o]){upd(o,fl&&(pr>e[o][i+1].first),i+1,lsw+1);}
			if(fl&&pr>nw+K){continue;}
			
			id=lower_bound(e[o^1]+1,e[o^1]+1+n[o^1],MP(nw+K,0ll))-e[o^1];
			while(e[o^1][id-1].second>nw+K) id--;
			
			array<int,2> ps,sp,st,opt;
			ps[o]=i+1,ps[o^1]=id;sp=ps;
			st[o]=nw+K*2,st[o^1]=nw+K;
			for(int j=0;j<2;j++){
				int L=ps[j],R=n[j]+1;
				while(L<R){
					int mid=(L+R)>>1;
					if(Min(j,ps[j],mid)+K*ps[j]*2-st[j]>0
					&& Max(j,ps[j],mid)+K*ps[j]*2-st[j]<=0) L=mid+1;
					else R=mid;
				}ps[j]=R;st[j]+=(ps[j]-sp[j])*K*2;
			/*	while(ps[j]<=n[j] && e[j][ps[j]].first<=st[j] && st[j]<e[j][ps[j]].second){
					ps[j]++,st[j]+=K*2;}*/
				if(ps[j]<=n[j]) opt[j]=(st[j]>=e[j][ps[j]].second);
				else opt[j]=0;
			}
			if(ps[o^1]-sp[o^1]<=ps[o]-sp[o]){
				int ls=ps[o^1]-sp[o^1];
				if(ls){
					upd2(o^1,0,sp[o^1]+1,sp[o^1]+ls,lsw+2);
					upd2(o,0,sp[o]+1,sp[o]+ls-1,lsw+3);
					lsw+=ls*2;res=max(res,lsw);
					upd(o,(e[o^1][sp[o^1]+ls-1].second>e[o][sp[o]+ls].first),sp[o]+ls,lsw+1);
				}
				//cout<<ps[o]<<' '<<ps[o^1]<<' '<<ls<<'\n';
				/*for(int i=0;i<ls;i++){
					lsw++;res=max(res,lsw);
					upd(o^1,0,sp[o^1]+i+1,lsw+1);
					lsw++;res=max(res,lsw);
					upd(o,(i==ls-1 && e[o^1][sp[o^1]+i].second>e[o][sp[o]+i+1].first),sp[o]+i+1,lsw+1);
				}*/if(opt[o^1]) continue;
				upd(o^1,e[o^1][sp[o^1]+ls].first<e[o][sp[o]+ls-1].second,sp[o^1]+ls,++lsw);
			}else{
				int ls=ps[o]-sp[o];//cout<<" "<<ls<<endl;
				//cout<<ps[o]<<' '<<ps[o^1]<<' '<<ls<<'\n';
				if(ls){
					upd2(o^1,0,sp[o^1]+1,sp[o^1]+ls,lsw+2);
					upd2(o,0,sp[o]+1,sp[o]+ls,lsw+3);
					lsw+=ls*2;res=max(res,lsw);
				}
				lsw++;res=max(res,lsw);
				upd(o^1,e[o^1][sp[o^1]+ls+1].first<e[o][sp[o]+ls-1].second,sp[o^1]+ls+1,lsw+1);
				if(opt[o]) continue;
				upd(o,e[o][sp[o]+ls].first<e[o^1][sp[o^1]+ls].second,sp[o]+ls,++lsw);
			}/*ps=sp;
				int rd=o;
				while(1){
					rd^=1,nw+=K,lsw++;
					int j=ps[rd]++;
					if(j>n[rd]) break;
					int nl=e[rd][j].first,nr=e[rd][j].second;
					if(nr<=nw){break;}
				//	cout<<rd<<' '<<j<<' '<<nw<<' '<<lsw<<'\n';
					if(nl<=nw){
						res=max(res,lsw);
						upd(rd,e[rd][j+1].first<e[rd^1][ps[rd^1]-1].second,j+1,lsw+1);
					}else{
						upd(rd,e[rd][j].first<e[rd^1][ps[rd^1]-1].second,j,lsw);
						break;
					}
				}*/
		}
	}printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0,Cf=1;char Cr=' ';
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-Cf;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+(Cr-'0');Cr=getchar();}
	return Ca*Cf;
}
```

::::
