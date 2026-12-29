# Cardinal Prescription Svelte

![ui-component](https://img.shields.io/badge/ui--component-1f6feb)
![belgium](https://img.shields.io/badge/belgium-d97706)
![cardinal](https://img.shields.io/badge/cardinal-7c3aed)
![e-prescription](https://img.shields.io/badge/e--prescription-7c3aed)
![sam](https://img.shields.io/badge/sam-7c3aed)
![svelte](https://img.shields.io/badge/svelte-555555)
![typescript](https://img.shields.io/badge/typescript-555555)

Svelte components that let healthcare professionals search for medicines, create electronic prescriptions, and send and
print them.

> [!NOTE]
> This version works with the Belgian SAM medicines database and Recip-e.

![Medication search with the results for "incre"](sc1.png)

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Run the demo](#run-the-demo)
- [Use the components](#use-the-components)
- [Before going to production](#before-going-to-production)
- [Related projects](#related-projects)
- [Help](#help)

## Features

- **Certificate management**: save the eHealth certificate in the browser, encrypted with a password.
- **Medication search**: find medicines by brand, active ingredient or non-medicinal product in SAM v2.
- **Prescription creation**: write free-text posology, with suggestions.
- **Sending**: send prescriptions to Recip-e through
  the [Freehealth Connector](https://github.com/icure/freehealth-connector) (FHC).
- **Printing**: show and print the prescriptions.

## Requirements

- Node.js and Yarn 4
- An iCure account, to access the SAM database. Create one for free in the [Cockpit](https://cockpit.icure.dev).
- A valid eHealth certificate (acceptance or production), to send prescriptions

## Run the demo

The components are not published on npm. This repository contains the components and a demo app that uses them.

```bash
git clone https://github.com/icure/cardinal-prescription-svelte.git
cd cardinal-prescription-svelte
yarn install
```

In `src/App.svelte`, replace the credentials in `initialiseSdk` with your own, and set your test `patient` and `hcp`
(the prescriber). Do not commit these values.

Then start the demo:

```bash
yarn dev
```

| Command        | What it does        |
|----------------|---------------------|
| `yarn dev`     | Starts the demo app |
| `yarn build`   | Builds the demo app |
| `yarn preview` | Shows the built app |
| `yarn check`   | Checks the types    |

## Use the components

| Component                                                     | Purpose                                              |
|---------------------------------------------------------------|------------------------------------------------------|
| [`CertificateUpload`](#certificateupload)                     | Saves the eHealth certificate                        |
| [`PrescribeMedicationsSearch`](#prescribemedicationssearch)   | Searches for medicines in SAM                        |
| [`MedicationPrescriptionModal`](#medicationprescriptionmodal) | Creates or modifies a prescription                   |
| [`Prescriptions`](#prescriptions)                             | Lists the prescriptions, with send and print buttons |
| [`PrescriptionPrintModal`](#prescriptionprintmodal)           | Shows a printable version                            |

The components are in `src/src/components`. See [`src/App.svelte`](src/App.svelte) for a complete example that connects
them all.

### CertificateUpload

```svelte
<CertificateUpload
  handleSave={(id, password) => {
    // The encrypted certificate is now saved in IndexedDB under this id
  }}
/>
```

The `id` is the prescriber's national number (SSIN). It is read from the name of the certificate file, so keep the
original name, which contains `SSIN=`.

Use the password of the eHealth certificate itself. The same password is used later to send prescriptions.

### PrescribeMedicationsSearch

First, create the SAM client:

```typescript
import {CardinalBeSamSdk, Credentials} from '@icure/cardinal-be-sam'

const sdk = (
  await CardinalBeSamSdk.initialize(
    undefined,
    'https://api.icure.cloud',
    new Credentials.UsernamePassword(username, password)
  )
).sam
```

Then pass it to the component:

```svelte
<PrescribeMedicationsSearch
  {sdk}
  deliveryEnvironment="P"
  short={true}
  disableInputEventsTracking={showModal}
  handleAddPrescription={(medication) => {
    // Pass this medication to MedicationPrescriptionModal
  }}
/>
```

| Property                     | Description                                                              |
|------------------------------|--------------------------------------------------------------------------|
| `sdk`                        | The SAM client                                                           |
| `deliveryEnvironment`        | `P` (public), `A` (ambulatory), `H` (hospital) or `R` (residential care) |
| `short`                      | `true` or `false`. Default: `false`                                      |
| `disableInputEventsTracking` | Set to `true` while the prescription window is open                      |
| `handleAddPrescription`      | Called with the medicine that the user selects                           |

### MedicationPrescriptionModal

To create a prescription, pass `medicationToPrescribe`:

```svelte
<MedicationPrescriptionModal
  modalTitle="Create a prescription"
  medicationToPrescribe={medication}
  handleSave={(newPrescriptions) => {
    // Add them to your list
  }}
  handleClose={() => {}}
/>
```

To modify one, pass `prescribedMedication` instead:

```svelte
<MedicationPrescriptionModal
  modalTitle="Modify a prescription"
  prescribedMedication={prescriptionToModify}
  handleSave={([modifiedPrescription]) => {
    // Replace it in your list
  }}
  handleClose={() => {}}
/>
```

### Prescriptions

```svelte
<Prescriptions
  {prescribedMedications}
  handleModifyPrescription={(prescription) => {
    // Open MedicationPrescriptionModal
  }}
  handleDeletePrescription={(prescription) => {
    // Remove it from your list
  }}
  handleSendPrescriptions={async () => {
    // Send to Recip-e, for example with sendRecipe from src/lib/fhc
  }}
  handlePrintPrescriptions={async () => {
    // Send if needed, then show PrescriptionPrintModal
  }}
/>
```

### PrescriptionPrintModal

```svelte
<PrescriptionPrintModal
  {prescribedMedications}
  prescriber={hcp}
  {patient}
  closeModal={() => {}}
/>
```

## Before going to production

- **Certification**: you need to pass the SAM and Recip-e certification to use these components in production. See
  the [status of the SAM requirements](docs/sam-requirements.md).
- **Environment**: `src/lib/fhc/index.ts` sends prescriptions to the FHC **acceptance** server. Change the address for
  production.
- **Vendor details**: replace the test vendor and package names in the same file with your own.
- **Language**: the medication search and the prescriptions sent are set to French (`fr`).

## Related projects

- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react): the React version
- [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular): the Angular version
- [freehealth-connector](https://github.com/icure/freehealth-connector): the connector to the Belgian eHealth platform

## Help

- [Cardinal documentation](https://docs.icure.com/)
- [Discord community](https://discord.gg/eJzV864ahA)
- Bugs: [open an issue](https://github.com/icure/cardinal-prescription-svelte/issues)
- Other questions: [contact@icure.com](mailto:contact@icure.com)
