你发现 $n = 13$ 可以通过从一个 $1 \sim 13$ 的集合中每次删去一个，可构造出 $13$ 个互不相同数列，且你每次选 $12$ 个就会有一个胜利。

所以你考虑将 $12$ 个数分成长度为 $12$ 的因数的几段，段数为 $m$，每次考虑删去 $k$ 段。方案数即为 $C_m^k$，也就是可以生成 $C_m^k$ 个不会同时胜利的清单，发现可以通过若干个这样的情况拼在一起，只要里面的数互不相同即可。

所以你考虑用背包求出 $f_i$ 表示构造 $i$ 个清单所需最少的数。记录一下长度，个数，以及从哪里转移的方便后面的输出。

代码有注释的，可以看一下。

::::success[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;

const int ri=55;
const int ys[7]={1,2,3,4,6,12};

int n,c[ri][ri],f[ri];
int siz[ri],cnt[ri],l[ri],zu[ri],dep;

void init(){//预处理组合数 
	memset(f,0x3f,sizeof f);
	f[0]=0;
	c[0][0]=1;
	for(int i=1;i<=50;i++) 
	    c[i][0]=1;
	for(int i=1;i<=50;i++){
		for(int j=1;j<=i;j++){
			c[i][j]=c[i-1][j]+c[i-1][j-1];
		}
	}
}

void dfs(int sy,int id,int las){
//sy：当前剩余多少个玩家没处理，id：处理到第几个数，las：上一个选的编号，保证清单是单调不降的。 
    if(id>12/siz[sy]){
    	for(int i=1;i<=12/siz[sy];i++){
    		for(int j=0;j<siz[sy];j++){
    			cout<<dep+(zu[i]-1)*siz[sy]+j<<" ";
			}
		}
		cout<<endl;
		return;
	}
	for(int i=las+1;i<=cnt[sy];i++){
		zu[id]=i;//表示选第 i 组 
		dfs(sy,id+1,i);
	} 
}

void sc(int sy){
	if(!sy) return;
	dfs(sy,1,0);
	dep+=siz[sy]*cnt[sy];//前面已经用过的数 
	sc(l[sy]);
}

int main(){
	init();
	cin>>n;
    if(n==1){
        for(int i=0;i<12;i++){
            cout<<i<<" ";
        }
        cout<<endl;
        return 0;
    }
	for(int i=0;i<=5;i++){
	    int s=ys[i];//长度 
		int cn=12/s;//段数 
        for(int j=cn+1;j<=50&&c[j][cn]<=50;j++){
        	for(int k=c[j][cn];k<=n;k++){
        		if(f[k]>f[k-c[j][cn]]+j*s){
        			f[k]=f[k-c[j][cn]]+j*s;
        		    siz[k]=s; cnt[k]=j;
					l[k]=k-c[j][cn];//记录从哪转移过来的，后面输出要用 
   				}
			}
		}//多重背包 
    }
	sc(n);//输出 
	return 0;
}
```
::::
