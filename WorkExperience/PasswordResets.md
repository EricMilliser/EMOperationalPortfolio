# Password Resets Routine (As of 2026)

(Disclaimer: This can potentially be an out of date routine beyond 2026 going into next year. Password standards are rapidly changing, especially as data center expansion and new technologies expand our compute capacity worldwide. The standards/policies used in this routine may or may not change. If you are following along with this, please double check your password policy and standards before any making any decisions/judgements.)

## Description:
Password resets are routine at many workplace due to policy, and every user is required to update their password to a new, unique one every 2-3 months. I often find myself helping users through the process, and or helping by calling the third-party team if an account/computer gets locked out.

## Routine:
1. Check policy standards for passwords
2. Login to computer
3. Ctrl+Alt+Del->"change a password"
4. Navigate in account settings to change password, providing a new one that matches policy
5. Write down as needed

## Situations that often arise:
1. User forgets to change password and is locked out, requires call to entra admin
2. User forgets password, attempts login too many times and bitlocker security activates, call to unlock to domain admin
3. User doesn't know where to change password, show where to change
4. User needs account setup, requires call to entra admin
5. User panicked learns of password reset, hasn't done previously and immmently needs it changed, calmly assist through process


## Reflections:
Very routine task, comes up every now and then, never entirely unique of a situation, though process usually is the same.

## Applications to Cyber:
Changing passwords is a critical step, and phishing sometimes leads with that premise. Sometimes a vulnerability exists in OAuth or password reset forms/tokens as well! Always look twice with passwords and never use the same one twice.
