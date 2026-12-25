### 前言：  
简单题，下面是我在模拟赛时的赛时做法。  
### 思路：  
发现我们要求的式子很恶心，不妨枚举 $\max\{|I_{boy}-I_{girl}|,|A_{boy}-A_{girl}|,|G_{boy}-G_{girl}|\}$，设其为 $x$，然后利用容斥思想，将答案加上：  
$$ \sum_{\substack{
|I_{boy}-I_{girl}|\le x\\
|A_{boy}-A_{girl}|\le x\\
|G_{boy}-G_{girl}|\le x}}\left(
I_{boy}\oplus I_{girl}\oplus A_{boy}\oplus A_{girl}\oplus G_{boy}\oplus G_{girl} \oplus x\right) $$  
再减去：  
$$ \sum_{\substack{
|I_{boy}-I_{girl}|< x\\
|A_{boy}-A_{girl}|< x\\
|G_{boy}-G_{girl}|< x}}\left(
I_{boy}\oplus I_{girl}\oplus A_{boy}\oplus A_{girl}\oplus G_{boy}\oplus G_{girl} \oplus x\right) $$   
那怎么计算后面这一个的值呢？拆位。我们设 $prei_{i,j,0/1}= \sum_{|I_{boy}-I_{girl}| \le x} [I_{boy}\oplus I_{girl} \text{ 的第 } j \text{ 位为 } 0/1]$，同理再定义 $prea_{i,j,0/1}$ 与 $preg_{i,j,0/1}$。计算贡献时，枚举位数 $j$，然后大力分讨一下这一位最后异或起来是 $0/1$，利用 $pre$ 数组计算个数即可。时间复杂度 $O(TV^2 \log V)$，可以通过此题。  

### 代码：   
```cpp
#include<bits/stdc++.h>
typedef unsigned long long ull;
using namespace std;
ull ans;
int T,ib,ab,gb,ig,ag,gg,tt;
int cnti[2005][12][2],cnta[2005][12][2],cntg[2005][12][2];
int prei[2005][12][2],prea[2005][12][2],preg[2005][12][2];
int main(){
	cin>>T;tt=T;while(T--){
		cin>>ib>>ab>>gb>>ig>>ag>>gg;ans=0;
		for(int i=0;i<=2000;i++){
			for(int k=0;k<=11;k++){
				cnti[i][k][0]=cnti[i][k][1]=prei[i][k][0]=prei[i][k][1]=0;
				cntg[i][k][0]=cntg[i][k][1]=preg[i][k][0]=preg[i][k][1]=0;
				cnta[i][k][0]=cnta[i][k][1]=prea[i][k][0]=prea[i][k][1]=0;
			}
		}
		for(int i=0;i<=ib;i++){
			for(int j=0;j<=ig;j++){
				for(int k=0;k<=11;k++){
					int num=((i^j)>>k)&1;
					cnti[abs(i-j)][k][num]++;
				}
			}
		}
		for(int i=0;i<=gb;i++){
			for(int j=0;j<=gg;j++){
				for(int k=0;k<=11;k++){
					int num=((i^j)>>k)&1;
					cntg[abs(i-j)][k][num]++;
				}
			}
		}
		for(int i=0;i<=ab;i++){
			for(int j=0;j<=ag;j++){
				for(int k=0;k<=11;k++){
					int num=((i^j)>>k)&1;
					cnta[abs(i-j)][k][num]++;
				}
			}
		}
		for(int k=0;k<=11;k++){
			prei[0][k][0]=cnti[0][k][0];prei[0][k][1]=cnti[0][k][1];
			preg[0][k][0]=cntg[0][k][0];preg[0][k][1]=cntg[0][k][1];
			prea[0][k][0]=cnta[0][k][0];prea[0][k][1]=cnta[0][k][1];
			for(int i=1;i<=2000;i++){
				prei[i][k][0]=(prei[i-1][k][0]+cnti[i][k][0]);
				prei[i][k][1]=(prei[i-1][k][1]+cnti[i][k][1]);
				preg[i][k][0]=(preg[i-1][k][0]+cntg[i][k][0]);
				preg[i][k][1]=(preg[i-1][k][1]+cntg[i][k][1]);
				prea[i][k][0]=(prea[i-1][k][0]+cnta[i][k][0]);
				prea[i][k][1]=(prea[i-1][k][1]+cnta[i][k][1]);
			}
		}// 上面这一段全部都是对 pre 数组的计算
		for(int i=0;i<=max({ig,ib,gb,gg,ab,ag});i++){
             // 枚举 x
			for(int dd=0;dd<=11;dd++){
				int num=(i>>dd)&1;
                //枚举位数
				for(int ii=0;ii<=1;ii++){
					for(int jj=0;jj<=1;jj++){
						for(int kk=0;kk<=1;kk++){
							if((ii+jj+kk+num)%2==1){
								if(i>=1) ans=(ans-1ll*prei[i-1][dd][ii]*preg[i-1][dd][jj]*prea[i-1][dd][kk]*(1<<dd));
								ans=(ans+1ll*prei[i][dd][ii]*preg[i][dd][jj]*prea[i][dd][kk]*(1<<dd));
								
							}
						}
					}
				}
				//大力容斥分讨
			}
		}
		cout<<"Case #"<<tt-T<<": "<<ans<<"\n";
	}
}

```
