## 1. 形式化题意

[题目传送门](https://www.luogu.com.cn/problem/P17705)

### 五个人带着自己的策略去打德州扑克改版规则，具体如下（按顺序进行）：
- 每人被给予两张暗牌。
- 大家轮流选择下注，拿出 $5$ 筹码，或者选择直接弃牌，结束本轮（不参与后面的奖池争夺但不用消耗筹码）。
- 荷官翻开三张公共牌。
- 大家继续选择第二轮是否下注，选择下注的依旧拿出 $5$ 筹码或者弃牌。
- 荷官再次翻开最后两张公共牌。
- 进行最后一轮下注，依旧 $5$ 筹码。
- 所有未弃牌的选手将自己两张暗牌与公共牌五张牌进行搭配，牌型最高者胜利获得本轮全员投入的筹码，牌型相同则看关键牌（组成这个牌型中最大的牌的点数），关键牌相等则看谁的序号更小谁获胜。

### 注意事项：
1. 此题中并没有 **平分** 的概念。
2. $\texttt{A}$ 可以同时作为 $\texttt{A2345}$ 和 $\texttt{10JQKA}$ 使用，且 $\texttt{A2345}$ 中关键牌点数为 $5$，$\texttt{10JQKA}$ 中关键牌点数为 $14$（即最大的，比 $\texttt{K}$ 大）。
3. 如果一轮并未结束但只剩一人，则游戏提前结束，此人获得本轮所有人投入的筹码。
4. 如果一轮开始时，一人并未持有筹码，则他不被允许参与游戏。
5. 如果第一轮下注前一个人不到 $15$ 筹码，则第一轮下注需下注全部筹码，后两轮无需下注（且不可弃牌）。
6. 永远都是第一个人先开始然后到第五个人

其中这五个人有自己独特的策略，我这里就不过多赘述了，因为会把题面完整的复制下来，白白浪费题解长度。（牌型也是，建议自己查看）

然后就是输入 $T$ 组数，一组 $15$ 个数，表示每轮荷官从上到下依次的 $15$ 张牌。

设读入的牌为 $x$，则该牌的点数为 $(x-1) \bmod 13$，该牌的花色为 $\lfloor (x-1) \div 13 \rfloor$。

#### 输入的小注意事项：
1. $\texttt{A}$ 的点数虽视为 $1$，但是它还是最大的牌
2. 假设某人筹码已归零，则荷官则不会给它发牌，也就是说，每有一人筹码归零，公共的 $5$ 张牌就会提前两张提前发

## 2. 代码实现

#### 2.1 初始化

我们先定义对于每个人的游戏数据的结构体：

```cpp
struct player{
	int chip=100,on=0,hs[2]={0,0},ds[2]={0,0},qi=0;
}a[10];//定义10纯多余，a[6]即可
/*chip:筹码
on:是否参与本轮游戏
hs[2]:两张暗牌的花色
ds[2]:两张暗牌的点数
qi:是否弃牌*/
```

然后每轮开局的初始化也不能少：

```cpp
void init(){
	cnt=1;//牌发到的地方，也算作是指针
	for(int i=1;i<=15;i++){
		cin>>p[i];
	}
	for(int i=1;i<=5;i++){
		ggds[i]=-1,gghs[i]=-1;//赋值公共牌，意义不大，可省去
		if(a[i].chip>0){//判断是否能参与本轮
			a[i].on=1;a[i].qi=0;
		}else{
			a[i].on=0;a[i].qi=-1;
		}
		if(a[i].on==1){//发牌
			a[i].hs[0]=(p[cnt]-1)/13;
			a[i].ds[0]=(p[cnt++]-1)%13+1;
			a[i].hs[1]=(p[cnt]-1)/13;
			a[i].ds[1]=(p[cnt++]-1)%13+1;
		}
	}
	for(int i=1;i<=5;i++){//公共牌
		gghs[i]=(p[cnt]-1)/13;
		ggds[i]=(p[cnt++]-1)%13+1;
	}
}
```

在写他们是否跟注时，还要写一个函数判断是否只剩一人没弃，如果有，则奖池直接给他且提前进入下一轮。

```cpp
int hzm(){//活着吗
	int ali=0,fai=0;
	for(int i=1;i<=5;i++){
		if(a[i].on==1&&a[i].qi==0){
			ali++;fai=i;
		}
	}
	if(ali==1){
		a[fai].chip+=jc;jc=0;return 1;
	}return 0;
}
```

```cpp
#define gcdh if(hzm()){continue;}  
```

#### 2.2 翻牌前下注轮

先是第一位，他如果筹码小于 $15$ 直接弃牌，且只有底牌花色相等才下注：

```cpp
		if(a[1].on==1){
			if(a[1].chip<15){
				a[1].qi=1;
			}else if(a[1].hs[0]==a[1].hs[1]){
				xz(1);tmp5++;
			}else{
				a[1].qi=1;
			}
		}
```

第二位，至少 $15$ 筹码或底牌双 $\texttt{A}$ :

```cpp
		if(a[2].on==1){
			if(a[2].chip>=15){
				xz(2);tmp5++;
			}else if(a[2].ds[0]==a[2].ds[1]&&a[2].ds[0]==1){
				xz(2);tmp5++;
			}else{
				a[2].qi=1;
			}
		}
```

第三位，至少一 $\texttt{A}$ 或点数差值小于 $3$：

```cpp
		if(a[3].on==1){
			if(a[3].ds[0]==1||a[3].ds[1]==1){
				xz(3);tmp5++;
			}else if(abs(a[3].ds[0]-a[3].ds[1])<3){//并不用判断A为14的情况，因为有一A也一定下注
				xz(3);tmp5++;
			}else{
				a[3].qi=1;
			}
		}
```

第四位，一张底牌点数高于 $\texttt{J}$：

```cpp
		if(a[4].on==1){
			if(a[4].ds[0]>=12||a[4].ds[1]>=12||a[4].ds[0]==1||a[4].ds[1]==1){
				xz(4);tmp5++;
			}else{
				a[4].qi=1;
			}
		}
```

第五位，当且仅当一人下注（前面的 $tmp5$ 就是这个作用的）：

```cpp
		if(a[5].on==1){
			if(tmp5==1){
				xz(5);
			}else{
				a[5].qi=1;
			}
		}
```

关于 `xz` 函数，字面意思，下注：

```cpp
void xz(int i){
	if(a[i].on==0)return;
	if(a[i].chip==0){}
	else if(a[i].chip<15){
		jc+=a[i].chip;a[i].chip=0;
	}else{
		jc+=5;a[i].chip-=5;
	}
}//jc=奖池
```

这个函数可有可不有，主要就是每次还要判断小于 $15$ 太烦了就定义了，注意后面两轮不能使用 `xz`，因为后面两轮每轮固定下注 $5$ 或者不用投钱（当且仅当第一轮下注且第一轮不足 $15$ 筹码）

#### 2.3 翻牌下注轮

本轮和第三轮下注需要注意，要特判这个人是否在第一轮筹码不足 $15$，如果发现这人筹码为 0 则直接跳过判断。

第一，五位不讲了，因为这两人总是在翻牌下注轮跟注。

第二位（三轮内最烦的一个），公共三张牌与两张暗牌的牌型至少有一对，或者差一张出顺子或同花：

```cpp
if(a[2].on==1&&a[2].qi==0&&a[2].chip>0){
		    int buc[15]={0},buc2[4]={0},flag=0,ds[5]={a[2].ds[0],a[2].ds[1],ggds[1],ggds[2],ggds[3]},hs[5]={a[2].hs[0],a[2].hs[1],gghs[1],gghs[2],gghs[3]};//buc统计出现的点数，buc2统计出现的花色
		    for(int i=0;i<5;i++){
		    	buc[ds[i]]++,buc2[hs[i]]++;
			}
		    for(int i=1;i<=13&&!flag;i++){
		    	if(buc[i]>=2)flag=1;//有对子
			}
		    for(int i=0;i<4&&!flag;i++){
		    	if(buc2[i]>=4)flag=1;//差一张同花或有同花
			}
		    for(int i=1;i<=9&&!flag;i++){
		    	if(buc[i]&&buc[i+1]&&buc[i+2]&&buc[i+3]&&buc[i+4]){
		    		flag=1;//顺子
				}
			}
		    if(!flag&&buc[10]&&buc[11]&&buc[12]&&buc[13]&&buc[1]){
		    	flag=1;//特判10JQKA
			}
		    int hf[10][5]={{1,2,3,4,5},{2,3,4,5,6},{3,4,5,6,7},{4,5,6,7,8},{5,6,7,8,9},{6,7,8,9,10},{7,8,9,10,11},{8,9,10,11,12},{9,10,11,12,13},{10,11,12,13,14}};//合法的顺子，统计如果出现四次则满足差一张对子的情况
		    for(int s=0;s<10&&!flag;s++){
		        int cnt=0;
		        for(int k=0;k<5;k++){
		            int v=hf[s][k];
		            if(v==14){
						if(buc[1]){
							cnt++;
						}
					}else if(buc[v]){
						cnt++;
					}
		        }
		        if(cnt>=4){
		        	flag=1;//差一张顺子
				}
		    }
		    if(flag){
				a[2].chip-=5;jc+=5;
			}else{
				a[2].qi=1;
			}
		}
```

第三位，公共牌两张牌相同且他没有就弃：

```cpp
		if(a[3].on==1&&a[3].qi==0&&a[3].chip>0){
			int flag=0,Ds=0;
			if(ggds[1]==ggds[2]){
				flag=1;Ds=ggds[1];
			}if(ggds[1]==ggds[3]){
				flag=1;Ds=ggds[1];
			}if(ggds[2]==ggds[3]){
				flag=1;Ds=ggds[2];
			}
			if(flag==0){
				a[3].chip-=5;jc+=5;
			}else if(a[3].ds[0]!=Ds&&a[3].ds[1]!=Ds){
				a[3].qi=1;
			}else{
				a[3].chip-=5;jc+=5;
			}
		}
```

第四位，持有比所有公共牌都大或相等的牌：

```cpp
		if(a[4].on==1&&a[4].qi==0&&a[4].chip>0){
			int maax=max(a[4].ds[0],a[4].ds[1]),maax2=max(ggds[1],max(ggds[2],ggds[3]));
			if(a[4].ds[0]==1||a[4].ds[1]==1)maax=14;
			if(ggds[1]==1||ggds[2]==1||ggds[3]==1)maax2=14;//特判A的情况
			if(maax>=maax2){
				a[4].chip-=5;jc+=5;
			}else{
				a[4].qi=1;
			}
		}
```

#### 2.4 第三轮下注

第三、五位跳过。

第一位，最好的牌型不差于一对，直接把第二轮第二人的拿过来一些：

```cpp
		if(a[1].on==1&&a[1].qi==0&&a[1].chip>0){
		    int buc[15]={0},buc2[4]={0},flag=0,ds[7]={a[1].ds[0],a[1].ds[1],ggds[1],ggds[2],ggds[3],ggds[4],ggds[5]},hs[7]={a[1].hs[0],a[1].hs[1],gghs[1],gghs[2],gghs[3],gghs[4],gghs[5]};
		    for(int i=0;i<7;i++){
		    	buc[ds[i]]++,buc2[hs[i]]++;
			}
		    for(int i=1;i<=13&&!flag;i++){
		    	if(buc[i]>=2){
		    		flag=1;
				}
			}
		    for(int i=0;i<4&&!flag;i++){
		    	if(buc2[i]>=5){
		    		flag=1;
				}
			}
		    for(int i=1;i<=9&&!flag;i++){
		    	if(buc[i]&&buc[i+1]&&buc[i+2]&&buc[i+3]&&buc[i+4]){
		    		flag=1;
				}
			}
		    if(!flag&&buc[10]&&buc[11]&&buc[12]&&buc[13]&&buc[1]){//依旧特判10JQKA
		    	flag=1;
			}
		    if(flag){
				a[1].chip-=5;jc+=5;
			}else{
				a[1].qi=1;
			}
		}
```

第二位，公共牌至少有四张同花色的牌就弃：

```cpp
if(a[2].on==1&&a[2].qi==0&&a[2].chip>0){
			int buc2[4]={0},flag=0;
			for(int i=1;i<=5;i++){
				buc2[gghs[i]]++;
			}
			for(int i=0;i<4;i++){
				if(buc2[i]>=4){
					flag=1;
				}
			}
			if(flag){
				a[2].qi=1;
			}else{
				a[2].chip-=5;jc+=5;
			}
		}
```

第四位，最好牌型不差于三条或至少有一对且该对关键牌高于公共牌第三高的点数就跟注：

```cpp
if(a[4].on==1&&a[4].qi==0&&a[4].chip>0){
		    int buc[15]={0},buc2[4]={0},has[15]={0};
		    int ds[7]={a[4].ds[0],a[4].ds[1],ggds[1],ggds[2],ggds[3],ggds[4],ggds[5]};
		    int hs[7]={a[4].hs[0],a[4].hs[1],gghs[1],gghs[2],gghs[3],gghs[4],gghs[5]};
		    for(int i=0;i<7;i++){
		        int v=ds[i]; if(v==1)v=14;
		        buc[v]++;buc2[hs[i]]++;
		        if(ds[i]==1){
					has[1]=1;has[14]=1;
				}else{
					has[ds[i]]=1;
				}
		    }
		    int flag=0;
		    for(int i=2;i<=14&&!flag;i++){
		    	if(buc[i]>=3){
		    		flag=1;
				}
			}
		    for(int i=0;i<4&&!flag;i++){
		    	if(buc2[i]>=5){
		    		flag=1;
				}
			}
		    for(int i=1;i<=10&&!flag;i++){
		        int flagg=1;
		        for(int j=0;j<5;j++){
		        	if(!has[i+j]){
		        		flagg=0;
					}
				}
		        if(flagg==1){
		        	flag=1;
				}
		    }
		    if(flag){
		        a[4].chip-=5;jc+=5;
		    }else{
		        int Ds=0;
		        for(int i=2;i<=14;i++){
		        	if(buc[i]>=2&&i>Ds){
		        		Ds=i;
					}
				}
		        if(Ds==0){
		            a[4].qi=1;
		        }else{
		            int tmpgg[5]={ggds[1],ggds[2],ggds[3],ggds[4],ggds[5]};
		            for(int i=0;i<5;i++){
		            	if(tmpgg[i]==1){
		            		tmpgg[i]=14;//A
						}
					}
		            sort(tmpgg,tmpgg+5);//排序即有第三高
		            if(Ds>tmpgg[2]){
						a[4].chip-=5;jc+=5;
					}
		            else{
		            	a[4].qi=1;
					}
		        }
		    }
		}
```

#### 2.5 统计

算是烦的一点，判断每个人的牌型以及关键牌，我是这么算的，定义一个函数然后返回该函数牌型等级（同花 $4$，顺子 $3$，三条 $2$，一对 $1$，高牌 $0$）$\times$ $100$ $+$ 关键牌数值：

```cpp
int pdpx(int id){
    int buc[15]={0},buc2[4]={0};
    int ds[7]={a[id].ds[0],a[id].ds[1],ggds[1],ggds[2],ggds[3],ggds[4],ggds[5]};
    int hs[7]={a[id].hs[0],a[id].hs[1],gghs[1],gghs[2],gghs[3],gghs[4],gghs[5]};
    for(int i=0;i<7;i++){
        int v=ds[i]; if(v==1)v=14;
        buc[v]++; buc2[hs[i]]++;
    }
	for(int i=0;i<4;i++){
	    if(buc2[i]>=5){//同花
	        int tmp[7],cntt=0;
	        for(int j=0;j<7;j++){
	            if(hs[j]==i){
	                int x=ds[j];
	                if(x==1)x=14;
	                tmp[cntt++]=x;
	            }
	        }
	        sort(tmp,tmp+cntt);
	        int maax=0;
	        for(int j=0;j<=cntt-5;j++){
	            if(tmp[j+4]-tmp[j]==4){
	                maax=tmp[j+4];break;
	            }
	        }
	        if(maax==0){
	        	maax=tmp[cntt-1];
			}
	        return 400+maax;
	    }
	}
    bool has[15]={0};
    for(int v=14;v>=2;v--){
    	if(buc[v]){
    		has[v]=1;
		}
	}
    if(buc[14]){
    	has[1]=1;
	}
    for(int i=10;i>=1;i--){
        if(has[i]&&has[i+1]&&has[i+2]&&has[i+3]&&has[i+4]){//顺子
            return 304+i;//i是最小的，i+4最大，所以300+4=304
        }
    }
    for(int i=14;i>=2;i--){
    	if(buc[i]>=3){//三条
    		return 200+i;
		}
	}
    for(int i=14;i>=2;i--){
    	if(buc[i]>=2){//对子
    		return 100+i;
		}
	}
    for(int i=14;i>=2;i--){
    	if(buc[i]){//高牌
    		return i;
		}
	}
    return 0;
}
```

循环内：

```cpp
		}gcdh
		int maax=0,maaxi=-1;
		for(int i=1;i<=5;i++){
			if(a[i].on!=1||a[i].qi!=0)continue;
			int tmp=pdpx(i);
			if(tmp>=maax){
				maax=tmp;maaxi=i;
			}
		}
		a[maaxi].chip+=jc;jc=0;
```

由于代码过长，已放入 [剪贴板](https://www.luogu.me/paste/ftlfe6k7)（无注释版）
