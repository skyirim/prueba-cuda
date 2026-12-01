# Plantilla para solicitar más cuota Spot de EC2 para C/CUDA

Utiliza esta plantilla en `prueba-cuda` cuando la comprobación previa a un lanzamiento confirme que la cuota regional **All G and VT Spot Instance Requests** (`L-3819A6DF`) disponible es insuficiente para una instancia Linux compatible. Mantén ese lanzamiento bloqueado mientras falte cuota.

## Antes de abrir el caso

1. Elige la región y el tipo de EC2 con los criterios de [hardware base](hardware-base.md) y [selección de Spot](precio-en-arranque.md). Comprueba que el tipo ofrece al menos 12 núcleos físicos de CPU x86-64, 31 GiB de RAM y una GPU NVIDIA completa con al menos 4.352 núcleos CUDA y 11.264 MiB de VRAM. Comprueba también el perfil de Linux, controlador y CUDA, incluido el destino `sm_75` de la referencia.
2. En la cuenta y región elegidas, anota la hora UTC, la cuota aplicada y los vCPU que ya computan contra esa cuota por instancias activas o solicitudes Spot pendientes. Cuenta cada instancia o solicitud una sola vez. La cuota libre es la aplicada menos el uso. Si la cuota libre cubre los vCPU predeterminados del tipo elegido, sigue el diagnóstico operativo para el error observado. [Cuotas de instancias Spot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html)
3. Si la cuota libre es insuficiente para el trabajo autorizado, solicita el **nuevo total regional** que cubra el uso simultáneo y la instancia que se necesita. Por ejemplo, con 0 vCPU en uso y una `g7e.8xlarge`, solicita 32 vCPU. Con 8 vCPU en uso que deban mantenerse, el total para esa misma instancia sería 40 vCPU. Los vCPU predeterminados cuentan para la cuota aunque se cambien los hilos por núcleo. [Opciones de CPU en EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html)
4. Revisa el historial de la cuota en [Service Quotas](https://console.aws.amazon.com/servicequotas/home) en esa misma región. Si ya hay un caso abierto para la misma necesidad, añade la justificación a ese caso. Si AWS rechazó una solicitud que sigue siendo pertinente, usa **Reopen case** cuando esté disponible. Si falta una solicitud, tramítala desde **Amazon EC2 → All G and VT Spot Instance Requests → Request increase at account-level**. Usa el mensaje siguiente como justificación cuando AWS pida el caso de uso o abra un caso para tramitarla. [Solicitar un aumento de cuota](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) · [Actualizar o reabrir un caso](https://docs.aws.amazon.com/awssupport/latest/user/monitoring-your-case.html)

Los errores de permisos, cuenta bloqueada y falta de capacidad Spot requieren su propio diagnóstico. Si la consulta de cuota falla, conserva el lanzamiento bloqueado hasta obtener el valor efectivo. Guarda los identificadores de cuenta y de caso y las comunicaciones de AWS en el canal privado de soporte.

## Mensaje en inglés para AWS Support

Sustituye los campos entre corchetes por valores comprobados. Para pedir la reconsideración de una denegación, omite el asunto y usa como primera frase «Could you please reconsider case [CASE_ID] and increase the All G and VT Spot Instance Requests quota (L-3819A6DF) from [APPLIED_QUOTA] to [REQUESTED_TOTAL] vCPUs in [REGION_NAME] ([REGION_CODE])?»

```text
Subject: EC2 Spot quota increase for Linux C/CUDA jobs in [REGION_NAME] ([REGION_CODE])

Hello AWS Support,

Could you please increase the All G and VT Spot Instance Requests quota (L-3819A6DF) from [APPLIED_QUOTA] to [REQUESTED_TOTAL] vCPUs in [REGION_NAME] ([REGION_CODE])? We need one [INSTANCE_TYPE] Spot instance for each authorized job.

This project is part of an undergraduate thesis on parallel programming applied to biomedical computing. We will compile and run C and NVIDIA CUDA programs on Linux and compare the results with those obtained on our university's reference server. The reference requires at least 12 physical CPU cores on x86-64, 31 GiB of RAM, and one full NVIDIA GPU with at least 4,352 CUDA cores and 11,264 MiB of usable GPU memory.

The selected [INSTANCE_TYPE] provides [CPU_CORES] CPU cores, [INSTANCE_VCPUS] default vCPUs, [RAM_GIB] GiB of RAM, and one full [GPU_MODEL] GPU with [GPU_CUDA_CORES] CUDA cores and [GPU_MEMORY_MIB] MiB of GPU memory. We will use it to compile C and CUDA, run representative tests on the GPU, and collect the results. Our CUDA compatibility tests cover both the EC2 GPU and the reference RTX 2080 Ti (sm_75).

On [CHECK_TIME_UTC], [USED_VCPUS] vCPUs counted against the regional quota, leaving [FREE_VCPUS] available. The requested total covers that usage and one [INSTANCE_TYPE] instance. We will terminate the instance when the job finishes or reaches its time limit.

Thank you for reviewing our request.
```

**Ejemplo de especificaciones.** Una `g7e.8xlarge` tiene 16 núcleos de CPU, 32 vCPU predeterminados, 256 GiB de RAM y una RTX PRO 6000 Blackwell Server Edition completa con 24.064 núcleos CUDA y 98.304 MiB de VRAM según EC2. Usa este tamaño si es el candidato elegido para ese lanzamiento. [EC2 acelerado](https://docs.aws.amazon.com/ec2/latest/instancetypes/ac.html) · [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/es-es/data-center/rtx-pro-6000-blackwell-server-edition/)

Después de la respuesta de AWS, comprueba el valor aplicado y el uso regional. Revalida el precio Spot y el resto de las condiciones de arranque antes de volver a intentar el trabajo. [Guía de CI GPU](aws-gpu-ci.md) · [Selección de Spot](precio-en-arranque.md)
