def get_details():
    name=input("Name:")
    emp_id=input("ID:")
    dept=input("department:")
    basic=float(input("basic salary"))
    return name,emp_id,dept,basic
def calculate_salary(basic):
    hra=basic*0.20
    da=basic*0.10
    pf=basic*0.12
    gross=basic+hra+da
    net=gross-pf
    return hra,da,pf,gross,net

def print_slip(name,emp_id,dept,basic,gross,net):
    print("\n---salary slip---")
    print("name:",name)
    print("ID:",emp_id)
    print("department:",dept)
    print("basic:",basic)
    print("gross:",gross)
    print("Net:",net)

name,emp_id,dept,basic=get_details()
hra,da,pf,gross,net=calculate_salary(basic)
print_slip(name,emp_id,dept,basic,gross,net)

    
output
Name:haripriya
ID:100
department:cs
basic salary50000

---salary slip---
name: haripriya
ID: 100
department: cs
basic: 50000.0
gross: 65000.0
Net: 59000.0
