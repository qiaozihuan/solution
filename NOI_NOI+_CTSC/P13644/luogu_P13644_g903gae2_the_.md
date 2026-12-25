时间 $O(n\sqrt q+q\log q)$，空间 $O(n\log q)$，目前最优解。

显然答案有可二分性，考虑整体二分答案。对于一个 $mid$，尝试 check 当前区间内所有询问是否在 $mid$ 层存在合法点。由于所有终止点都在同一层，因此每个初始点只可能影响一个终止点。可以直接扫描线，对每个终止点维护使它合法的最右左端点，总的最右左端点只会不断右移。单次 check 复杂度 $O(n+q)$，注意这里的 $q$ 是区间内询问数，而 $n$ 是总点数。

显然不可能二分到叶子，设定阈值 $B$，带权二分到区间内可能的终止点数不超过 $B$ 时停止二分，这样我们在 $O(\frac{n^2}{B}+q\log(\frac{n}{B}))$ 的时间内把询问划分成了 $O(\frac{n}{B})$ 组，每一组的可能答案在某个区间内，而深度在这个区间内的点数不超过 $B$（事实上，不二分而是直接以 $B$ 为点数块长对层做上面的 check 可以做到几乎同样的效果，但二分另有作用）。

对于剩余的部分，一个想法是按照 @T0mle 题解中所写的那样，使用分块合并的方法逐个判断。但即使可以离线，时空同样为 $O(n\sqrt n)$ 或 $O(q\sqrt n)$，需要多层分块的技巧优化空间或牺牲时间平衡，且常数较大。

这一做法并没有充分利用二分结果的性质。发现我们如果直接求出现次数进行判断，那么只需求出每组内最深的点求出现次数，其余点的值可以由儿子的值加和再加上自身贡献得到。而某一层的答案是容易处理的，扫描线时记录当前的出现次数，可以 $O(n+qB)$ 处理，这里 $q$ 同样是区间内询问数。取 $B=\frac{n}{\sqrt q}$，总时间 $O(n\sqrt q+q\log q)$。

上述做法若某个区间内询问较多，仍需 $n\sqrt q$ 空间，尝试优化。将二分改为，二分到区间内终止点数不超过 $B$，询问数不超过 $B'$ 时停止。由于分治深度不超过 $\log(\frac{n}{B})$，分治复杂度 $O(\frac{n^2}{B}+\frac{nq\log(\frac{n}{B})}{B'}+q\log(\frac{n}{B}))$。取 $B'=\sqrt q\log q$，时间复杂度不变，空间复杂度 $O(n\log q+q)$。

::::info[code]
```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<cstring>
#include<cmath>
using namespace std;
int n,q,w,sr1,sr2,fc[100010],B1,B2,dfn[100010][2],cdfn,fa[100010],qx[100010],fqx1[100010],fqx2[100010],co[100010],fd[2000010],fwd[100010],ffd[100010],d[100010];
pair<int,int> qz[100010],qxf[100010];
vector<int> b[100010],dpf[100010],f[100010];
void ycl(int k,int kfa,int dp){
	fa[k]=kfa;
	fc[dp]++;
	dpf[dp].push_back(k);
	dfn[k][0]=++cdfn;
	for(auto i:b[k])
		if(i!=kfa)
			ycl(i,k,dp+1);
	dfn[k][1]=cdfn;
}
bool cmp(int x,int y){
	return qz[x].second<qz[y].second;
}
void qj(int l,int r,int fl,int fr){
	if(fl>fr)
		return;
	if(l==r){
		for(int i=fl;i<=fr;i++)
			d[qx[i]]=l;
		return;
	}
	if(fc[r]-fc[l-1]<=B1 && fr-fl+1<=B2){
		memset(fd+1,0,(fc[r]-fc[l-1])*(fr-fl+1)*4);
		for(int i=l,c=0;i<=r;i++)
			for(auto j:dpf[i]){
				c++;
				fwd[j]=(c-1)*(fr-fl+1);
			}
		memset(co,0,sizeof(co));
		for(auto i:dpf[r])
			for(int j=dfn[i][0]+1;j<=dfn[i][1];j++)
				co[j]=i;
		for(int i=fl;i<=fr;i++){
			qxf[(i-fl)*2+1]={qz[qx[i]].first-1,fl-i-1};
			qxf[(i-fl)*2+2]={qz[qx[i]].second,i-fl+1};
		}
		sort(qxf+1,qxf+(fr-fl+1)*2+1);
		for(int i1=1,i2=1;i2<=(fr-fl+1)*2;i2++){
			while(i1<=qxf[i2].first && i1<=n){
				ffd[co[dfn[i1][0]]]++;
				i1++;
			}
			for(auto j:dpf[r]){
				if(qxf[i2].second>0)
					fd[fwd[j]+qxf[i2].second]+=ffd[j];
				else
					fd[fwd[j]-qxf[i2].second]-=ffd[j];
			}
		}
		for(int i=r;i>=l;i--){
			for(auto j:dpf[i]){
				for(int k=fl;k<=fr;k++){
					if(d[qx[k]])
						continue;
					if(qz[qx[k]].first<=j && j<=qz[qx[k]].second)
						fd[fwd[j]+k-fl+1]++;
					if(fd[fwd[j]+k-fl+1]>=w)
						d[qx[k]]=i;
					else
						fd[fwd[fa[j]]+k-fl+1]+=fd[fwd[j]+k-fl+1];
				}
			}
		}
		return;
	}
	int mi=l+1;
	for(int i=1<<__lg(r-l);i;i>>=1)
		if(mi+i<=r && (fc[mi+i-1]-fc[l-1])*2<=fc[r]-fc[l-1])
			mi+=i;
	if(mi<r && (fc[mi]-fc[l-1])*2-fc[r]+fc[l-1]<=fc[r]-fc[l-1]-(fc[mi-1]-fc[l-1])*2)
		mi++;
	memset(co,0,sizeof(co));
	for(auto i:dpf[mi])
		for(int j=dfn[i][0];j<=dfn[i][1];j++)
			co[j]=i;
	int idw=0,fqx1n=0,fqx2n=0;
	for(int i1=1,i2=fl;i2<=fr;i2++){
		while(i1<=qz[qx[i2]].second && i1<=n){
			if(co[dfn[i1][0]]){
				f[co[dfn[i1][0]]].push_back(i1);
				if(f[co[dfn[i1][0]]].size()>=w)
					idw=max(idw,f[co[dfn[i1][0]]][f[co[dfn[i1][0]]].size()-w]);
			}
			i1++;
		}
		if(qz[qx[i2]].first<=idw)
			fqx2[++fqx2n]=qx[i2];
		else
			fqx1[++fqx1n]=qx[i2];
	}
	for(auto i:dpf[mi]){
		vector<int> _;
		f[i].swap(_);
	}
	memcpy(qx+fl,fqx1+1,fqx1n*4);
	memcpy(qx+fl+fqx1n,fqx2+1,fqx2n*4);
	qj(l,mi-1,fl,fl+fqx1n-1);
	qj(mi,r,fl+fqx1n,fr);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q>>w;
	if(!q)
		return 0;
	for(int i=1;i<n;i++){
		cin>>sr1>>sr2;
		b[sr1].push_back(sr2);
		b[sr2].push_back(sr1);
	}
	ycl(1,0,1);
	B1=n/sqrt(q);
	B2=sqrt(q)*log2(q);
	for(int i=1;i<=n;i++)
		fc[i]+=fc[i-1];
	for(int i=1;i<=q;i++){
		cin>>qz[i].first>>qz[i].second;
		qx[i]=i;
	}
	sort(qx+1,qx+q+1,cmp);
	qj(1,n,1,q);
	for(int i=1;i<=q;i++)
		cout<<d[i]<<'\n';
	return 0;
}
```

::::
