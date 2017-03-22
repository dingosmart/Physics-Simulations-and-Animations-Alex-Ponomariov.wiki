Simulation of the regulator.
1. Setting
Conditions: We have water temperature control system at the outlet of the cooling system using the PI controller, the control valve providing mixing of cold water with a temperature deviation from setpoint. The controller parameters to choose their own. Cold water temperature from 10º to 30º. Temperature after the system is growing at 10º. Behind it is embedded input for cold water with a controllable valve.
Objective: Manage automatically the cold water supply valve, change the values ​​of the cold water temperature. Show the status of the control valve and the temperature before and after the real-time blending (1 second interval).


The problem is solved from the equations of volumes and in view of Ohm's law for the hydraulics.

Моделирование работы регулятора.
1. Задание
Условия: Имеем систему управления температурой воды на выходе охлаждающей системы с помощью ПИ регулятора, управляющего клапаном, обеспечивающим подмешивание холодной воды при отклонении температуры от заданного значения. Параметры регулятора подобрать самостоятельно. Температура холодной воды от 10º  до 30º. Температура после прохождения системы растет на 10º. За ней  врезан вход для холодной воды с управляемым клапаном.
Задача: Управлять автоматически клапаном  подачи холодной воды, изменять значения температуры холодной воды. Показывать состояние управляющего клапана и температуру до  и после смешивания в  режиме реального времени (с интервалом 1 с). 


Задача решается из составления уравнения объемов и с учетом закона Ома для гидравлики.

Полностью решение содержится в файле 
[Example #1](Physics-Simulations-and-Animations-Alex-Ponomariov-/Example №1 PI controller.rar)
Математическая модель : 
[мат модель](Physics-Simulations-and-Animations-Alex-Ponomariov-/Pi controller.xlsx)


Объект написанной на основе математической модели
`
namespace WindowsFormsApp
{
    /// <summary>
    ///  Температура на выходе, 
    /// </summary>



    class Teplo
    {
        public Teplo(double X_in)
        {//иницилизирующий конструктор
            T_In = X_in;
            T_hot = T_In + 10;
            T_out = T_hot;
            Fz = 0;
            F1 = 0.5;
            F2 = 0;
            Fc = 0.04;
        }

        public double T_out {set; get;}
        public double T_hot { set; get; }
        public double T_In { set; get; }
        public double Fz { set; get; }
        public double F1 { set; get; }
        public double F2 { set; get; }
        public double Fc { set; get; }

        public void reset_to_zero() {

            T_out = 0;
            T_hot = 0;
            T_In = 0;
            Fz = 0;
            F2 = 0;
            


        }

        public void  Iteracia(double TT)
        {
            // в случае простого открывания задвижки

            T_In = TT;
            if ((F2 < 0.5) && (F2 >= 0))
            {
                F2 = F2 + Fc; // накапливаем значение задвижки
            }
            else {
                F2 = 0.5; //  в случае уже достижения максимума
            }
            if ((F1 + F2) > 1)
            {
                Fz = 1; // случай полностью открытой задвижки
            }
            else
            {
                Fz = F1 + F2; // считаем коэф. открытия задижки
            }
            
            T_out = T_In*(Fz/2)+(T_In+10)*(1- Fz/2); // считаем  температуру выхода жидкости
        }
        public void Iteracia_flag(double TT, bool flag)
        {
            // в случае простого открывания задвижки

            T_In = TT;

            if (flag)
            { // открываем клапан
                if (Fz==0)
                {
                    Fz =F1; // накапливаем значение задвижки
                }
                else
                { if ((Fz+F2+Fc < 1)&&(Fz>=F1))
                    {

                        F2 = F2 + Fc;
                        Fz = Fz + F2;
                    }
                    else {
                        Fz = 1;
                        F2 = 0;
                    }
                
                }
                
             
            }
            else // flag
            {
                if (Fz >= 1)
                {
                    Fz = Fz - F1;

                }
             else
                {
                    F2 = F2 + Fc;
                    if ((Fz - F2) > 0)
                    {
                        Fz = Fz - F2;
                    }
                    else {
                        Fz = 0; F2 = 0;

                    }
                   
                }




                

            }
            
            

            T_out = T_In * (Fz / 2) + (T_In + 10) * (1 - Fz / 2); // считаем  температуру выхода жидкости
        }


    }
}
`