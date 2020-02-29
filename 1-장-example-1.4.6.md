'''
코딩 더 매트릭스 1장 example과 task, problem 코드 정리 
'''

# 1_4

#Example 1_4_1

Pr = {"heads":1/2,"tails":1/2}

#Example 1_4_2

Pr = {1:1/6,2:1/6,3:1/6,4:1/6,5:1/6,6:1/6}

#Example 1_4_3

Pr = {'HH':1/4,'HT':1/4,'TH':1/4,'TT':1/4}

#Example 1_4_4

temp = {"A":9,"B":2,"C":2,"D":4,"E":12,"F":2,"G":3,
        "H":2,"I":9,"J":1,"K":1,"L":1,"M":2,"N":6,
        "O":8,"P":2,"Q":1,"R":6,"S":4,"T":6,"U":4,
        "V":2,"W":2,"X":1,"Y":2,"Z":1}

scrabble = {}
for i in temp.keys():
    scrabble.update({i:temp[i]/sum([j for j in temp.values()])})

scrabble

#Example 1_4_6

def test_even_odd(x):
    if x % 2 ==0:
        return 0
    else:
        return 1 