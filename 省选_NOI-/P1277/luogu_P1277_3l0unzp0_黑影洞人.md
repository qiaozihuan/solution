考虑高斯消元。

根据题目给出的数据，可以稳定得到十四个方程（先不考虑退化）。
令第 $i$ 行和为 $a_i$，第 $j$ 行和为 $b_j$，正对角线和为 $d_1$，逆对角线和为 $d_2$。
$$
x_{i,0}+x_{i,1}+x_{i,2}+x_{i,3}=a_i(i=0,1,2,3)
$$
$$
x_{0,j}+x_{1,j}+x_{2,j}+x_{3,j}=b_j(j=0,1,2,3)
$$
$$
x_{0,0}+x_{1,1}+x_{2,2}+x_{3,3}=d_1
$$
$$
x_{0,3}+x_{1,2}+x_{2,1}+x_{3,0}=d_2
$$
然后再加上题目给出的四个位置的值：
$$
x_{i_t,j_t}=k_t(t=1,2,3,4)
$$

对这个方程组高斯消元，显然，这是一个一定存在自由元的方程组。（代码实现使用 1-index）

```cpp
int ii=1;
for(int j=1;j<=16;j++){//枚举每个未知数
  int now=-1;
  for(int i=ii;i<=tot;i++){
    if(fabs(a[i][j])>eps){//找到所有方程中这一元的最小值
      if(now==-1||fabs(a[i][j])>fabs(a[now][j]))now=i;
    }
  }
  if(now!=-1){//如果方程中找得到这一元常规消元操作
    for(int k=1;k<=17;k++)swap(a[now][k],a[ii][k]);
    double div=a[ii][j];
    for(int k=1;k<=17;k++)a[ii][k]/=div;
    for(int i=1;i<=tot;i++){
      if(i!=ii&&fabs(a[i][j])>eps){
        double fac=a[i][j];
        for(int k=1;k<=17;k++){
          a[i][k]-=fac*a[ii][k];
        }
      }
    }
    row[j]=ii;//这一元对于的行数
    ii++;
  }else fre.push_back(j);//找不到，说明枚举到的元为自由元
}
```
现在我们得到了若干自由元，要使得方程组有解，我们可以 dfs 每个自由元，自由元的数量极少，因此我们可以快速算出答案。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define N 20
using namespace std;
double eps=1e-9;
int aa[N],b[N];//行和，列和
double a[N][N];
int c[N][N],vis[N][N];
int d1,d2;
int tot,flg;
int ans[N],val[N],row[N];
vector<int>fre;
int id(int i,int j){return (i-1)*4+j;}
int getup(int i,int j){
	int up=min(aa[i],b[j]);
	if(i==j)up=min(up,d1);
	if(i==5-j)up=min(up,d2);
	return up;
}
void dfs(int id){
	if(flg)return;
	if(id==fre.size()){
		bool fd=1;
		for(int i=1;i<=16;i++){
			if(row[i]>0){
				int r=row[i];
				double res=a[r][17];
				for(int x:fre)res-=a[r][x]*val[x];
				double rd=round(res);
				if(fabs(res-rd)>eps||rd<1){
					fd=0;
					break;
				}
				val[i]=rd;
			}
		}
		if(fd){
			for(int i=1;i<=16;i++)ans[i]=round(val[i]);
			flg=1;
		}
		return;
	}
	int x=fre[id];
	int lim=getup((x-1)/4+1,(x-1)%4+1);
	for(int i=1;i<=lim;i++){
		val[x]=i;
		dfs(id+1);
		if(flg)return;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	for(int i=1;i<=4;i++)cin>>aa[i];
	for(int i=1;i<=4;i++)cin>>b[i];
	cin>>d1>>d2;
	for(int x=1;x<=4;x++){
		int i,j,k;
		cin>>i>>j>>k;
		i++,j++;
		c[i][j]=k;
		vis[i][j]=1;
		a[++tot][id(i,j)]=1;
		a[tot][17]=k;
	}
	for(int i=1;i<=4;i++){
		int sum=aa[i],all=0;
		++tot;
		for(int j=1;j<=4;j++){
			if(vis[i][j]){
				sum-=c[i][j];	
				continue;
			}
			a[tot][id(i,j)]=1;
			all++;
		}
		a[tot][17]=sum;
		if(all==0)tot--;
	}
	for(int j=1;j<=4;j++){
		int sum=b[j],all=0;
		++tot;
		for(int i=1;i<=4;i++){
			if(vis[i][j]){
				sum-=c[i][j];
				continue;	
			}
			a[tot][id(i,j)]=1;
			all++;
		}
		a[tot][17]=sum;
		if(all==0)tot--;
	}
	int sum=d1,all=0;
	tot++;
	for(int i=1;i<=4;i++){
		if(vis[i][i]){
			sum-=c[i][i];
			continue;
		}
		a[tot][id(i,i)]=1;
		all++;
	}
	a[tot][17]=sum;
	if(all==0)tot--;
	tot++;
	sum=d2,all=0;
	for(int i=1;i<=4;i++){
		if(vis[i][5-i]){
			sum-=c[i][5-i];
			continue;
		}
		a[tot][id(i,5-i)]=1;
		all++;
	}
	a[tot][17]=sum;
	if(all==0)tot--;
//	cerr<<tot<<"\n";
//	for(int i=1;i<=tot;i++){
//		for(int j=1;j<=17;j++)cerr<<a[i][j]<<" ";
//		cerr<<"\n";
//	}
	int ii=1;
	for(int j=1;j<=16;j++){
		int now=-1;
		for(int i=ii;i<=tot;i++){
			if(fabs(a[i][j])>eps){
				if(now==-1||fabs(a[i][j])>fabs(a[now][j]))now=i;
			}
		}
		if(now!=-1){
			for(int k=1;k<=17;k++)swap(a[now][k],a[ii][k]);
			double div=a[ii][j];
			for(int k=1;k<=17;k++)a[ii][k]/=div;
			for(int i=1;i<=tot;i++){
				if(i!=ii&&fabs(a[i][j])>eps){
					double fac=a[i][j];
					for(int k=1;k<=17;k++){
						a[i][k]-=fac*a[ii][k];
					}
				}
			}
			row[j]=ii;
			ii++;
		}else fre.push_back(j);
	}
//	cerr<<"free:\n";
//	for(auto x:fre)cerr<<x<<" ";
//	cerr<<"\n";
//	for(int i=1;i<=16;i++)cerr<<i<<":"<<row[i]<<"\n";
//	cerr<<"\n";
//	cerr<<tot<<"\n";
//	for(int i=1;i<=tot;i++){
//		for(int j=1;j<=17;j++)cerr<<(int)a[i][j]<<" ";
//		cerr<<"\n";
//	}
	dfs(0);
	for(int i=1;i<=4;i++){
		for(int j=1;j<=4;j++)cout<<ans[id(i,j)]<<" ";
		cout<<"\n";
	}
	return 0;
}
/*
130 120 172 140 157 93 144 168 66 195 0 1 15 1 3 49 2 2 16 3 0 33
*/

```
